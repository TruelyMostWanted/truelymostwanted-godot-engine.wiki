# Simple resource formats

`ResourceLoader.register_extension_loader()` and `ResourceSaver.register_extension_saver()` connect a file extension with a function (a `Callable`) that loads or saves the file, instead of a full `ResourceFormatLoader` and `ResourceFormatSaver`. The engine creates a real loader or saver behind the scenes, so the format works everywhere a built-in one does: `load()`, `load_threaded_request()`, the resource cache, `exists()`, `get_resource_type()` and `ResourceSaver.save()`.

The examples use a resource `QuizSet` with `questions: PackedStringArray`, stored one question per line in `.quiz` files.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

Register formats early, for example in an autoload. The extension has no leading dot, is case-insensitive and may contain dots (`"quiz.txt"`).

**GDScript**
```gdscript
# quiz_formats.gd, an autoload
extends Node

func _enter_tree():
    ResourceLoader.register_extension_loader("quiz", _load_quiz, &"QuizSet")
    ResourceSaver.register_extension_saver("quiz", _save_quiz, &"QuizSet")

static func _load_quiz(path: String) -> Variant:
    var file := FileAccess.open(path, FileAccess.READ)
    if file == null:
        return FileAccess.get_open_error()
    var quiz := QuizSet.new()
    quiz.questions = file.get_as_text().split("\n", false)
    return quiz

static func _save_quiz(quiz: QuizSet, path: String) -> Error:
    var file := FileAccess.open(path, FileAccess.WRITE)
    if file == null:
        return FileAccess.get_open_error()
    file.store_string("\n".join(quiz.questions))
    return OK

# Anywhere later:
var quiz: QuizSet = load("res://data/questions.quiz")
ResourceSaver.save(quiz, "user://my_questions.quiz")
```

**C#**
```csharp
public partial class QuizFormats : Node
{
    public override void _EnterTree()
    {
        ResourceLoader.RegisterExtensionLoader("quiz", Callable.From<string, Variant>(LoadQuiz), "QuizSet");
        ResourceSaver.RegisterExtensionSaver("quiz", Callable.From<Resource, string, int>(SaveQuiz), "QuizSet");
    }

    private static Variant LoadQuiz(string path)
    {
        using var file = FileAccess.Open(path, FileAccess.ModeFlags.Read);
        if (file == null)
        {
            return (int)FileAccess.GetOpenError();
        }
        var quiz = new QuizSet();
        quiz.Questions = file.GetAsText().Split('\n', System.StringSplitOptions.RemoveEmptyEntries);
        return quiz;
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
}

// Anywhere later:
var quiz = GD.Load<QuizSet>("res://data/questions.quiz");
ResourceSaver.Save(quiz, "user://my_questions.quiz");
```

**C++ (GDExtension)**
```cpp
static Variant load_quiz(const String &p_path) {
    Ref<FileAccess> file = FileAccess::open(p_path, FileAccess::READ);
    if (file.is_null()) {
        return FileAccess::get_open_error();
    }
    Ref<QuizSet> quiz;
    quiz.instantiate();
    quiz->set_questions(file->get_as_text().split("\n", false));
    return quiz;
}

static Error save_quiz(const Ref<Resource> &p_resource, const String &p_path) {
    Ref<QuizSet> quiz = p_resource;
    Ref<FileAccess> file = FileAccess::open(p_path, FileAccess::WRITE);
    if (quiz.is_null() || file.is_null()) {
        return ERR_CANT_CREATE;
    }
    file->store_string(String("\n").join(quiz->get_questions()));
    return OK;
}

void initialize_quiz_module(ModuleInitializationLevel p_level) {
    if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) {
        return;
    }
    GDREGISTER_CLASS(QuizSet);
    ResourceLoader::get_singleton()->register_extension_loader("quiz", callable_mp_static(&load_quiz), "QuizSet");
    ResourceSaver::get_singleton()->register_extension_saver("quiz", callable_mp_static(&save_quiz), "QuizSet");
}

void uninitialize_quiz_module(ModuleInitializationLevel p_level) {
    if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) {
        return;
    }
    ResourceLoader::get_singleton()->unregister_extension_loader("quiz");
    ResourceSaver::get_singleton()->unregister_extension_saver("quiz");
}
```

## Reference

| Method | Purpose |
|---|---|
| `ResourceLoader.register_extension_loader(extension, load, type = &"Resource", at_front = false)` | `load(path) -> Resource` (or an `Error` code). |
| `ResourceSaver.register_extension_saver(extension, save, type = &"Resource", at_front = false)` | `save(resource, path) -> Error`; a GDScript function without a return value counts as `OK`. |
| `unregister_extension_loader(extension)` / `unregister_extension_saver(extension)` | Remove the format. Loading afterwards fails with `No loader found for resource`. All are removed at engine shutdown. |
| `has_extension_loader(extension)` / `has_extension_saver(extension)` | Whether one is registered. |

`type` is a native `Resource` class or a global script class that extends `Resource`; other classes give `ERR_INVALID_PARAMETER`.

- **Loading:** `load(path, type_hint)` only uses the format if `type` is the hint or inherits it. `get_resource_type()` returns `type` (or its native base class for a script class). `get_recognized_extensions_for_type()` lists the extension for `type` and its bases.
- **Saving:** only resources of `type` or a subclass; others give `ERR_FILE_UNRECOGNIZED`.
- `at_front = true` puts the format in front of all others (for example to read `.json` files of one type with an own function). Otherwise built-in formats for the same extension are asked first.

```gdscript
ResourceLoader.register_extension_loader("cfg.json", _load_settings, &"GameSettings")
print(ResourceLoader.get_resource_type("res://game.cfg.json")) # Resource (native base of GameSettings)
```

| Situation | Result |
|---|---|
| Load function returns an `Error` code | `load()` returns `null` and prints `Can't load '<path>' with the resource extension '<ext>': <error>.` |
| Load function returns `ERR_FILE_UNRECOGNIZED` | No message; the next matching loader is tried |
| Load function returns `null`, `OK` or a non-`Resource` | `load()` returns `null` with an error message |
| Save function returns an `Error` other than `OK` | `ResourceSaver.save()` returns it and prints an error |
| Wrong number or type of arguments | The call error is printed, loading or saving fails |
| The object the `Callable` is bound to was freed | `ERR_UNAVAILABLE` and a message naming the extension |
| Invalid extension, callable or type | `ERR_INVALID_PARAMETER`, nothing is registered |

Registering the same extension again replaces the function, so tool scripts and hot reload can simply register again.

Threads: the function runs on the loading or saving thread (a worker thread with `load_threaded_request()`); no engine lock is held. Prefer static functions, do not touch the scene tree from a bound method, and unregister a bound method before its object is freed.

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS | ✔ | Functions may run on worker threads with `load_threaded_request()`. |
| Android, iOS | ✔ | Files from the APK/PCK and `user://`. |
| Web | ✔ | Default export is single-threaded, the function runs on the main thread; `user://` lives in IndexedDB. C# on the Web depends on Godot's .NET Web support (not verified for 4.8 beta). |

## Limitations

- No dependencies, UIDs, import or `rename_dependencies()`: formats that need them still subclass `ResourceFormatLoader` / `ResourceFormatSaver`. No `.uid` files are created; refer to files by path.
- Save flags (`ResourceSaver.FLAG_*`) and the original path of a load are not passed to the functions.
- One load and one save function per extension; several extensions need one call each.
- One function call per load or save (with C#, one crossing into managed code).

Classes: [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver). Godot docs: [Custom resource format loaders](https://docs.godotengine.org/en/stable/contributing/development/core_and_modules/custom_resource_format_loaders.html).
Issue: #35
