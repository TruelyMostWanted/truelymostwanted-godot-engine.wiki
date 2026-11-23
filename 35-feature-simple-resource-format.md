# Simple resource formats with one call

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Registering a load function](#registering-a-load-function)<br>
5\. [Registering a save function](#registering-a-save-function)<br>
6\. [Types and type hints](#types-and-type-hints)<br>
7\. [Errors](#errors)<br>
8\. [Threads](#threads)<br>
9\. [Unregistering](#unregistering)<br>
10\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

To add a file format to Godot, a project normally writes a `ResourceFormatLoader` and a `ResourceFormatSaver` with several virtual methods each and registers both. For a small data format, such as a list of quiz questions in a text file, that is a lot of code.

This engine adds `register_extension()` to `ResourceLoader` and `ResourceSaver`. One call connects a file extension with a function (a `Callable`) that loads or saves the file. Behind the scenes the engine creates a real format loader or saver and registers it in the normal way, so the format works everywhere a built-in format works: `load()`, `ResourceLoader.load_threaded_request()`, the resource cache, `ResourceLoader.exists()`, `ResourceLoader.get_resource_type()` and `ResourceSaver.save()`.

The examples on this page use a small resource class `QuizSet` with one property `questions: PackedStringArray`, stored as one question per line in files ending with `.quiz`.

## References

- [Class-ResourceLoader](Class-ResourceLoader)
- [Class-ResourceSaver](Class-ResourceSaver)
- Issue: [#35](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/35)
- Concept: [#6](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/6)
- Checks: [`35-feature-simple-resource-format/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/35-feature-simple-resource-format) in godot-custom-build-project
- Godot docs: [Custom resource format loaders](https://docs.godotengine.org/en/stable/contributing/development/core_and_modules/custom_resource_format_loaders.html)

## What is not covered

- Dependencies, UIDs, import and `rename_dependencies()`: formats that need them still subclass `ResourceFormatLoader` / `ResourceFormatSaver`.
- Save flags (`ResourceSaver.FLAG_*`) and the original path of a load are not passed to the functions.
- Conversion through plain data objects (DTOs), save slots and per-entry CRUD helpers stay in the projects.

## Registering a load function

`ResourceLoader.register_extension(extension, load, type = &"Resource", at_front = false)` registers `load` for files whose name ends with `extension`. The extension is written without the leading dot, is case-insensitive and may contain dots (`"quiz.txt"`). The function receives the path and returns the resource.

Register formats early, for example in an autoload, so that they are known before the first file is loaded.

**GDScript**
```gdscript
# quiz_formats.gd, an autoload
extends Node

func _enter_tree():
    ResourceLoader.register_extension("quiz", _load_quiz, &"QuizSet")

static func _load_quiz(path: String) -> Variant:
    var file := FileAccess.open(path, FileAccess.READ)
    if file == null:
        return FileAccess.get_open_error()
    var quiz := QuizSet.new()
    quiz.questions = file.get_as_text().split("\n", false)
    return quiz

# Anywhere later:
var quiz: QuizSet = load("res://data/questions.quiz")
```

**C#**
```csharp
public partial class QuizFormats : Node
{
    public override void _EnterTree()
    {
        ResourceLoader.RegisterExtension("quiz", Callable.From<string, Variant>(LoadQuiz), "QuizSet");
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
}

// Anywhere later:
var quiz = GD.Load<QuizSet>("res://data/questions.quiz");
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

void initialize_quiz_module(ModuleInitializationLevel p_level) {
    if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) {
        return;
    }
    GDREGISTER_CLASS(QuizSet);
    ResourceLoader::get_singleton()->register_extension("quiz", callable_mp_static(&load_quiz), "QuizSet");
}
```

## Registering a save function

`ResourceSaver.register_extension(extension, save, type = &"Resource", at_front = false)` registers `save` for paths ending with `extension`. The function receives the resource and the path and returns an `Error`; a GDScript function without a return value counts as `OK`.

**GDScript**
```gdscript
func _enter_tree():
    ResourceSaver.register_extension("quiz", _save_quiz, &"QuizSet")

static func _save_quiz(quiz: QuizSet, path: String) -> Error:
    var file := FileAccess.open(path, FileAccess.WRITE)
    if file == null:
        return FileAccess.get_open_error()
    file.store_string("\n".join(quiz.questions))
    return OK

# Anywhere later:
ResourceSaver.save(quiz, "user://my_questions.quiz")
```

**C#**
```csharp
public override void _EnterTree()
{
    ResourceSaver.RegisterExtension("quiz", Callable.From<Resource, string, int>(SaveQuiz), "QuizSet");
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

// Anywhere later:
ResourceSaver.Save(quiz, "user://my_questions.quiz");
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

ResourceSaver::get_singleton()->register_extension("quiz", callable_mp_static(&save_quiz), "QuizSet");
```

## Types and type hints

`type` is the class of the resources of the format: a native `Resource` class or a global script class (`class_name`) that extends `Resource`. Other classes are rejected with `ERR_INVALID_PARAMETER`.

- **Loading:** `load(path, type_hint)` only uses the format if `type` is the hint or inherits it. `ResourceLoader.get_resource_type()` returns `type`, or its native base class for a script class; `ResourceLoader.get_recognized_extensions_for_type()` lists the extension for `type` and its base classes.
- **Saving:** the format only saves resources of `type` or of a class that inherits it. For other resources `ResourceSaver.save()` returns `ERR_FILE_UNRECOGNIZED`.
- `at_front = true` puts the format in front of all other loaders or savers, for example to read `.json` files of one type with an own function. Without it, built-in formats for the same extension are asked first.

**GDScript**
```gdscript
ResourceLoader.register_extension("cfg.json", _load_settings, &"GameSettings")
print(ResourceLoader.get_resource_type("res://game.cfg.json")) # Resource (native base of GameSettings)
```

**C#**
```csharp
ResourceLoader.RegisterExtension("cfg.json", Callable.From<string, Variant>(LoadSettings), "GameSettings");
GD.Print(ResourceLoader.GetResourceType("res://game.cfg.json"));
```

**C++ (GDExtension)**
```cpp
ResourceLoader::get_singleton()->register_extension("cfg.json", callable_mp_static(&load_settings), "GameSettings");
UtilityFunctions::print(ResourceLoader::get_singleton()->get_resource_type("res://game.cfg.json"));
```

## Errors

| Situation | Result |
|---|---|
| Load function returns an `Error` code | `load()` returns `null` and prints `Can't load '<path>' with the resource extension '<ext>': <error>.` |
| Load function returns `ERR_FILE_UNRECOGNIZED` | No message; the next loader that recognizes the file is tried |
| Load function returns `null`, `OK` or something that is not a `Resource` | `load()` returns `null` with an error message |
| Save function returns an `Error` code other than `OK` | `ResourceSaver.save()` returns that code and prints an error |
| The function has the wrong number or type of arguments | The call error is printed, loading or saving fails |
| The object the `Callable` is bound to was freed | Fails with `ERR_UNAVAILABLE` and a message naming the extension |
| Invalid extension, callable or type in `register_extension()` | `ERR_INVALID_PARAMETER`, nothing is registered |

Registering the same extension again replaces the previous function, so tool scripts and hot reload can simply register again.

## Threads

The function runs on the thread that loads or saves. `load()` and `ResourceSaver.save()` call it on the calling thread; `ResourceLoader.load_threaded_request()` calls it on a worker thread. No engine lock is held while it runs, so it may itself load other resources.

- Prefer static functions that only read or write the file and create the resource.
- A method bound to a node or another object must not touch the scene tree when it may run on a worker thread.
- Unregister a bound method before its object is freed.

## Unregistering

`unregister_extension(extension)` removes the format; `is_extension_registered(extension)` tells whether one is registered. Loading a file of a removed format fails with the usual `No loader found for resource` error. All registrations are removed when the engine shuts down, before the script languages finish.

**GDScript**
```gdscript
func _exit_tree():
    ResourceLoader.unregister_extension("quiz")
    ResourceSaver.unregister_extension("quiz")
```

**C#**
```csharp
public override void _ExitTree()
{
    ResourceLoader.UnregisterExtension("quiz");
    ResourceSaver.UnregisterExtension("quiz");
}
```

**C++ (GDExtension)**
```cpp
void uninitialize_quiz_module(ModuleInitializationLevel p_level) {
    if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) {
        return;
    }
    ResourceLoader::get_singleton()->unregister_extension("quiz");
    ResourceSaver::get_singleton()->unregister_extension("quiz");
}
```

## Limitations

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | Functions may run on worker threads with `load_threaded_request()` |
| Linux | ✔ | Same as Windows |
| macOS | ✔ | Same as Windows |
| Android | ✔ | Files from the APK/PCK and `user://` |
| iOS | ✔ | Files from the PCK and `user://` |
| Web | ✔ | GDScript: the default export is single-threaded, so the function always runs on the main thread; `user://` lives in IndexedDB. C# on the Web depends on Godot's .NET Web support (not verified for 4.8 beta) |

- One function call per load or save; with C# that is one crossing into managed code. This is small compared to reading the file.
- No `.uid` files are created or read for these files; refer to them by path.
- Each extension has one load function and one save function. Formats with several extensions need one call per extension.
