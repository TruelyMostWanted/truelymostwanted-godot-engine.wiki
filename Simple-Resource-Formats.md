# Simple resource formats

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#35](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/35) [!67](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/67)

Teach the engine a new file format with two functions instead of a `ResourceFormatLoader` and a `ResourceFormatSaver` class. After one call per function, `load()`, `ResourceSaver.save()`, the resource cache, `exists()` and background loading work for the new extension like for any built-in format.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Load and save a file format with two functions](#load-and-save-a-file-format-with-two-functions)<br>
3\. [Limit a format to one resource type](#limit-a-format-to-one-resource-type)<br>
4\. [Report a broken file](#report-a-broken-file)<br>
5\. [Further](#further)
<!-- /toc -->

## How it works

`ResourceLoader.register_extension_loader()` connects an extension with a `Callable` that takes the path and returns the resource. `ResourceSaver.register_extension_saver()` connects it with a `Callable` that takes the resource and the path and returns an `Error`. The engine wraps them in a real loader and saver, so the format takes part in the [Loader Index](Loader-Index) and in threaded loading. Registering the same extension again replaces the function, which suits hot reload and tool scripts.

Full API: [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver).

## Load and save a file format with two functions

The example stores a `QuizSet` resource (`questions: PackedStringArray`) as a `.quiz` file with one question per line. Register the format early, for example in an autoload. The extension has no leading dot and may contain dots (`"quiz.txt"`).

**GDScript**
```gdscript
# quiz_formats.gd, an autoload
extends Node

func _enter_tree() -> void:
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
```

```gdscript
var quiz: QuizSet = load("res://simple-resource-formats/resources/questions.quiz")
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
        return new QuizSet { Questions = file.GetAsText().Split('\n', System.StringSplitOptions.RemoveEmptyEntries) };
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
```

```csharp
var quiz = GD.Load<QuizSet>("res://simple-resource-formats/resources/questions.quiz");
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

The functions run on the thread that loads or saves (a worker thread with `load_threaded_request()`). Prefer static functions and don't touch the scene tree in them.

![Editor Output panel: .quiz file loaded as QuizSet with its 3 questions, exists true, save OK, and the saved file content](images/Simple-Resource-Formats/quiz-format.png)

## Limit a format to one resource type

The third argument (`&"QuizSet"` above) ties the format to a native `Resource` class or a global script class. `load(path, type_hint)` then uses the format only when the type fits the hint, and the saver only accepts resources of that type; others get `ERR_FILE_UNRECOGNIZED`. Pass `at_front = true` to put your function before the built-in loaders, for example to read `.json` files of one type with your own code:

**GDScript**
```gdscript
ResourceLoader.register_extension_loader("cfg.json", _load_settings, &"GameSettings", true)
```

**C#**
```csharp
ResourceLoader.RegisterExtensionLoader("cfg.json", Callable.From<string, Variant>(LoadSettings), "GameSettings", true);
```

**C++ (GDExtension)**
```cpp
ResourceLoader::get_singleton()->register_extension_loader("cfg.json", callable_mp_static(&load_settings), "GameSettings", true);
```

## Report a broken file

Return an `Error` code from the load function. `load()` then returns `null` and prints an error with the path and the extension. Return `ERR_FILE_UNRECOGNIZED` to pass the file on to the next loader without a message. To give the player the reason, print it with `push_error()` and load with [`load_result()`](Load-Results).

**GDScript**
```gdscript
static func _load_quiz(path: String) -> Variant:
	var text := FileAccess.get_file_as_string(path)
	if text.is_empty():
		push_error("'%s' has no questions." % path)
		return ERR_FILE_CORRUPT
	var quiz := QuizSet.new()
	quiz.questions = text.split("\n", false)
	return quiz
```

**C#**
```csharp
private static Variant LoadQuiz(string path)
{
    string text = FileAccess.GetFileAsString(path);
    if (text.Length == 0)
    {
        GD.PushError($"'{path}' has no questions.");
        return (int)Error.FileCorrupt;
    }
    return new QuizSet { Questions = text.Split('\n', System.StringSplitOptions.RemoveEmptyEntries) };
}
```

**C++ (GDExtension)**
```cpp
static Variant load_quiz(const String &p_path) {
	String text = FileAccess::get_file_as_string(p_path);
	if (text.is_empty()) {
		UtilityFunctions::push_error("'", p_path, "' has no questions.");
		return ERR_FILE_CORRUPT;
	}
	Ref<QuizSet> quiz;
	quiz.instantiate();
	quiz->set_questions(text.split("\n", false));
	return quiz;
}
```

## Further

- **Limits:** No dependencies, UIDs or import: formats that need them still subclass `ResourceFormatLoader` and `ResourceFormatSaver`. Save flags and the original path of a load are not passed to the functions. One load and one save function per extension. Unregister a function bound to an object before the object is freed; otherwise loading fails with `ERR_UNAVAILABLE`.
- **Platforms:** All platforms. On the Web (single-threaded export), the functions run on the main thread; `user://` lives in IndexedDB.
- **Related:** [Resource Format Limits](Resource-Format-Limits), [Loader Index](Loader-Index), [Load Results](Load-Results). For INI, CSV, XML, TOML, YAML and JSON you need no format of your own: plain files already load as resources ([Text Serialization](Text-Serialization)).
- Class reference: [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver).
- Test project: [`simple-resource-formats`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/simple-resource-formats)

Issue: #35
