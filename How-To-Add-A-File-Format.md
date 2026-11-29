# How to add a file format

When you call `load("res://song.wav")` or `ResourceSaver.save(res, "user://data.toml")`, Godot asks a list of **loaders** and **savers**: "can you read/write this?". Adding a file format means adding one loader and/or one saver to that list. This page shows how, using two real formats of this fork: **WAV at runtime** (`.wav` files without import, [Audio Files](Audio-Files)) and **TOML** ([TOML](TOML)).

Code links point to a fixed commit, so the line numbers stay correct even when the files change later.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Where the files go](#where-the-files-go)<br>
3\. [Names and file layout](#names-and-file-layout)<br>
4\. [Step by step](#step-by-step)<br>
&emsp;4.1\. [The loader](#the-loader)<br>
&emsp;4.2\. [The saver](#the-saver)<br>
&emsp;4.3\. [Error codes](#error-codes)<br>
&emsp;4.4\. [Register it](#register-it)<br>
&emsp;4.5\. [Text formats: the shortcut](#text-formats-the-shortcut)<br>
5\. [Our rules for file formats](#our-rules-for-file-formats)<br>
6\. [Can I do this from GDScript, C# or GDExtension?](#can-i-do-this-from-gdscript-c-or-gdextension)<br>
7\. [Checklist and common mistakes](#checklist-and-common-mistakes)
<!-- /toc -->

## How it works

| Class | Job | Called by |
|---|---|---|
| `ResourceFormatLoader` | file → `Resource` | `load()`, `ResourceLoader.load()`, `preload`, scenes that use the file |
| `ResourceFormatSaver` | `Resource` → file | `ResourceSaver.save()`, the editor's Save |

Both are registered once at startup. For a path, the `ResourceLoader` goes through the loaders in order and takes the first one that **recognizes** it (by extension, and by type if one was asked for). The same goes for savers.

There is a second kind of registry in this fork: **text formats** for `ResourceTextSerializer.serialize(resource, format)`. A module registers a write and a parse function for its `Format` value. That's how JSON, TOML, YAML, … all work through one API.

And there's a third, related thing: **importers** (`EditorImportPlugin`), which turn a source file into an engine resource **in the editor** and write the result to `.godot/imported/`. A loader works at runtime too, on any path (`user://`, mods). See [How to add an importer](How-To-Add-An-Importer-And-Context-Menu).

## Where the files go

| What | Folder | Example |
|---|---|---|
| Format of a core type | `core/io/` | `core/io/resource_format_text_data.*` |
| Format of a scene type (audio, image, font) | next to the type, file `<type>_resource_format.*` | `scene/resources/audio/audio_stream_wav_resource_format.*` |
| Format of a module | `modules/<name>/resource_format_<name>.*` | `modules/toml/resource_format_toml.*` |
| Registration | the matching `register_*_types.cpp` or the module's `register_types.cpp` | |

## Names and file layout

- Classes: `ResourceFormatLoader<What>` and `ResourceFormatSaver<What>`: `ResourceFormatLoaderAudioStreamWAV`, `ResourceFormatSaverResourceTOML`.
- Both in one file pair.
- Use `GDSOFTCLASS` instead of `GDCLASS`: loaders are internal helpers, not classes that scripts see.

## Step by step

### The loader

Header, [`audio_stream_wav_resource_format.h` (lines 39–50)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/resources/audio/audio_stream_wav_resource_format.h#L39-L50):

```cpp
class ResourceFormatLoaderAudioStreamWAV : public ResourceFormatLoader {
	GDSOFTCLASS(ResourceFormatLoaderAudioStreamWAV, ResourceFormatLoader);

public:
	virtual Ref<Resource> load(const String &p_path, const String &p_original_path = "", Error *r_error = nullptr, bool p_use_sub_threads = false, float *r_progress = nullptr, CacheMode p_cache_mode = CACHE_MODE_REUSE) override;
	virtual void get_recognized_extensions(List<String> *p_extensions) const override;
	virtual bool recognize_path(const String &p_path, const String &p_for_type = String()) const override;
	virtual bool handles_type(const String &p_type) const override;
	virtual String get_resource_type(const String &p_path) const override;
};
```

The four small methods tell the `ResourceLoader` what you can do. [`audio_stream_wav_resource_format.cpp` (lines 90–111)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/resources/audio/audio_stream_wav_resource_format.cpp#L90-L111):

```cpp
void ResourceFormatLoaderAudioStreamWAV::get_recognized_extensions(List<String> *p_extensions) const {
	p_extensions->push_back("wav"); // Lowercase, without the dot.
}

bool ResourceFormatLoaderAudioStreamWAV::recognize_path(const String &p_path, const String &p_for_type) const {
	if (!ResourceFormatLoader::recognize_path(p_path, p_for_type)) {
		return false;
	}
	// Imported WAV files are loaded by ResourceFormatImporter (same rule as the other source formats).
	return !is_imported_path(p_path);
}

bool ResourceFormatLoaderAudioStreamWAV::handles_type(const String &p_type) const {
	return ClassDB::is_parent_class("AudioStreamWAV", p_type); // "Can you give me an AudioStream?" → yes.
}

String ResourceFormatLoaderAudioStreamWAV::get_resource_type(const String &p_path) const {
	if (p_path.get_extension().to_lower() != "wav" || is_imported_path(p_path)) {
		return String();
	}
	return "AudioStreamWAV"; // The class the file becomes, without loading it.
}
```

You only need `recognize_path()` if extensions alone are not enough (here: leave imported files to the importer).

Then `load()` itself, [lines 63–88](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/resources/audio/audio_stream_wav_resource_format.cpp#L63-L88), shortened:

```cpp
Ref<Resource> ResourceFormatLoaderAudioStreamWAV::load(const String &p_path, const String &p_original_path, Error *r_error, bool p_use_sub_threads, float *r_progress, CacheMode p_cache_mode) {
	if (r_error) {
		*r_error = ERR_FILE_CANT_OPEN; // 1. Assume failure.
	}

	Error err = OK;
	const Vector<uint8_t> data = FileAccess::get_file_as_bytes(p_path, &err);
	ERR_FAIL_COND_V_MSG(err != OK || data.is_empty(), Ref<Resource>(), vformat("Cannot read WAV file: %s.", p_path));

	Ref<AudioStreamWAV> stream = AudioStreamWAV::load_from_buffer(data, Dictionary());
	if (stream.is_null()) {
		if (r_error) {
			*r_error = ERR_FILE_CORRUPT; // 2. Say *why* it failed.
		}
		ERR_FAIL_V_MSG(Ref<Resource>(), vformat("Cannot load WAV file: %s.", p_path));
	}

	if (r_progress) {
		*r_progress = 1.0f;
	}
	if (r_error) {
		*r_error = OK; // 3. Success only at the very end.
	}
	return stream;
}
```

Things to watch:

- `r_error` and `r_progress` may be `nullptr`. Always check before writing.
- Read through `FileAccess`, never with `fopen`. Then `res://`, `user://`, PCK files and our [path prefixes](Path-Prefixes) all work, also on Android and the Web.
- Keep the parsing in the **resource class** (`AudioStreamWAV::load_from_buffer()`), not in the loader. Then games can parse bytes from memory too, and the loader stays tiny.

### The saver

Header, [lines 54–64](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/resources/audio/audio_stream_wav_resource_format.h#L54-L64), and the code, [`audio_stream_wav_resource_format.cpp` (lines 120–144)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/resources/audio/audio_stream_wav_resource_format.cpp#L120-L144):

```cpp
Error ResourceFormatSaverAudioStreamWAV::save(const Ref<Resource> &p_resource, const String &p_path, uint32_t p_flags) {
	Ref<AudioStreamWAV> stream = p_resource;
	ERR_FAIL_COND_V(stream.is_null(), ERR_INVALID_PARAMETER);
	ERR_FAIL_COND_V_MSG(p_path.get_extension().to_lower() != "wav", ERR_FILE_UNRECOGNIZED, vformat("Cannot save AudioStreamWAV to %s: only .wav files are supported.", p_path));
	ERR_FAIL_COND_V_MSG(!_can_save_format(stream.ptr()), ERR_UNAVAILABLE, vformat("Cannot save AudioStreamWAV to %s: only 8-bit and 16-bit PCM data can be written (not IMA ADPCM or QOA).", p_path));
	return stream->save_to_wav(p_path);
}

// Which extensions to offer in a save dialog for this resource.
void ResourceFormatSaverAudioStreamWAV::get_recognized_extensions(const Ref<Resource> &p_resource, List<String> *p_extensions) const {
	const AudioStreamWAV *stream = Object::cast_to<AudioStreamWAV>(*p_resource);
	if (stream != nullptr && _can_save_format(stream)) {
		p_extensions->push_back("wav");
	}
}

// "Can you save this resource at all?"
bool ResourceFormatSaverAudioStreamWAV::recognize(const Ref<Resource> &p_resource) const {
	return Object::cast_to<AudioStreamWAV>(*p_resource) != nullptr;
}
```

Every failure has a clear message that says what went wrong **and** what is possible instead.

### Error codes

Return the code that tells the caller what happened. The common ones:

| Code | Meaning |
|---|---|
| `OK` | done |
| `ERR_FILE_CANT_OPEN` / `ERR_FILE_NOT_FOUND` | the file can't be read |
| `ERR_FILE_CORRUPT` | the file is there but broken |
| `ERR_FILE_UNRECOGNIZED` | not my format (another loader may try; don't print in that case) |
| `ERR_INVALID_PARAMETER` | wrong resource type passed in |
| `ERR_INVALID_DATA` | the resource can't be written as it is (e.g. empty) |
| `ERR_UNAVAILABLE` | not supported (a feature of the format we can't write, or a module that is switched off) |

### Register it

Loaders and savers are kept in **static `Ref`s**, added at startup and removed at shutdown. For WAV in [`scene/register_scene_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/register_scene_types.cpp#L1150-L1157):

```cpp
// Top of the file (lines 417–418).
static Ref<ResourceFormatSaverAudioStreamWAV> resource_saver_audio_stream_wav;
static Ref<ResourceFormatLoaderAudioStreamWAV> resource_loader_audio_stream_wav;

// register_scene_types() (lines 1150–1157).
if constexpr (GD_IS_CLASS_ENABLED(AudioStreamWAV)) {
	// Not at the front: ResourceFormatImporter keeps precedence for imported WAV files.
	resource_saver_audio_stream_wav.instantiate();
	ResourceSaver::add_resource_format_saver(resource_saver_audio_stream_wav);

	resource_loader_audio_stream_wav.instantiate();
	ResourceLoader::add_resource_format_loader(resource_loader_audio_stream_wav);
}

// unregister_scene_types() (lines 1492–1499).
if constexpr (GD_IS_CLASS_ENABLED(AudioStreamWAV)) {
	ResourceSaver::remove_resource_format_saver(resource_saver_audio_stream_wav);
	resource_saver_audio_stream_wav.unref();
	ResourceLoader::remove_resource_format_loader(resource_loader_audio_stream_wav);
	resource_loader_audio_stream_wav.unref();
}
```

- `add_resource_format_loader(loader, true)` puts it **at the front** of the list. Only do that if you must win against an existing loader for the same extension; by default add at the end.
- `GD_IS_CLASS_ENABLED(...)` skips the format when the class is disabled in a slimmed-down build.
- In a module, the same goes into `register_types.cpp` at `MODULE_INITIALIZATION_LEVEL_SCENE` (see [How to add a module](How-To-Add-A-Module#register_typescpp)).

### Text formats: the shortcut

For a **text** format that stores any resource as a tree (like JSON, INI, TOML, YAML), you don't write `load()` and `save()` yourself. Inherit the fork's base classes in `core/io/resource_format_text_tree.h` and implement three small methods. All of TOML's loader and saver, [`modules/toml/resource_format_toml.h` (lines 36–51)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/modules/toml/resource_format_toml.h#L36-L51):

```cpp
class ResourceFormatLoaderResourceTOML : public ResourceFormatLoaderTextTree {
	GDSOFTCLASS(ResourceFormatLoaderResourceTOML, ResourceFormatLoaderTextTree);

protected:
	virtual String _get_extension() const override { return "toml"; }
	virtual Error _parse_text(const String &p_text, const String &p_type_hint, Ref<Resource> &r_resource, String &r_error) const override;
	virtual String _get_marker_type(const String &p_text) const override; // The `$type` written at the top of the file.
};

class ResourceFormatSaverResourceTOML : public ResourceFormatSaverTextTree {
	GDSOFTCLASS(ResourceFormatSaverResourceTOML, ResourceFormatSaverTextTree);

protected:
	virtual String _get_extension() const override { return "toml"; }
	virtual Error _write_text(const Ref<Resource> &p_resource, String &r_text, String &r_error) const override;
};
```

The base class ([`resource_format_text_tree.h` (lines 40–65)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/core/io/resource_format_text_tree.h#L40-L65)) does the file reading, type detection and error handling. Return `ERR_FILE_UNRECOGNIZED` from `_parse_text()` (without printing) when the file is not yours, so the next loader may try.

Then register the format with the text registry as well, so `ResourceTextSerializer.serialize(res, FORMAT_TOML)` works. [`modules/toml/register_types.cpp` (line 100 and 108)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/modules/toml/register_types.cpp#L100):

```cpp
ResourceTextSerializer::register_format(ResourceTextSerializer::FORMAT_TOML, &TOML::write_resource, &_parse_toml_format);
// ... and in uninitialize:
ResourceTextSerializer::unregister_format(ResourceTextSerializer::FORMAT_TOML);
```

A **new** built-in text format also needs a new value in the `ResourceTextSerializer::Format` enum (at the end, never renumbered). Without the module, that value returns `ERR_UNAVAILABLE`. See [Text Serialization](Text-Serialization) for the user side.

## Our rules for file formats

- Loaders read through `FileAccess`, so every path kind works (`res://`, `user://`, PCK, prefixes) on every platform, including the Web.
- Parsing lives in the resource class (`load_from_buffer()`, `parse()`), the loader only connects it. Games can then parse from memory.
- Clear error codes and messages; `ERR_FILE_UNRECOGNIZED` silently when it's not your file.
- Imported files stay with the importer (`recognize_path()` like WAV).
- Text formats: same API shape everywhere: `parse(text)`, `stringify(data)`, `serialize(resource)`, `deserialize(text)` (see [`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md), "Textformate").

## Can I do this from GDScript, C# or GDExtension?

Yes. Godot has script versions of both classes. A loader or saver with a **global class name** is registered automatically when the project starts.

**GDScript**
```gdscript
@tool
class_name MyFormatLoader
extends ResourceFormatLoader

func _get_recognized_extensions() -> PackedStringArray:
	return PackedStringArray(["mydata"])

func _handles_type(type: StringName) -> bool:
	return ClassDB.is_parent_class("Resource", type)

func _get_resource_type(path: String) -> String:
	return "Resource" if path.get_extension().to_lower() == "mydata" else ""

func _load(path: String, original_path: String, use_sub_threads: bool, cache_mode: int) -> Variant:
	var file := FileAccess.open(path, FileAccess.READ)
	if file == null:
		return FileAccess.get_open_error() # Return an Error to fail.
	var res := MyData.new()
	res.text = file.get_as_text()
	return res
```

**C#** (`[GlobalClass]` makes it register automatically)
```csharp
using Godot;

[Tool, GlobalClass]
public partial class MyFormatSaver : ResourceFormatSaver
{
    public override string[] _GetRecognizedExtensions(Resource resource)
    {
        return resource is MyData ? new[] { "mydata" } : System.Array.Empty<string>();
    }

    public override bool _Recognize(Resource resource)
    {
        return resource is MyData;
    }

    public override Error _Save(Resource resource, string path, uint flags)
    {
        using var file = FileAccess.Open(path, FileAccess.ModeFlags.Write);
        if (file == null)
        {
            return FileAccess.GetOpenError();
        }
        file.StoreString(((MyData)resource).Text);
        return Error.Ok;
    }
}
```

(`MyData` is a made-up resource with a `text` property.)

**C++ (GDExtension)**: subclass `ResourceFormatLoader` / `ResourceFormatSaver` from `godot_cpp`, override the same underscore methods, and register an instance in your `initialize` with `ResourceLoader::get_singleton()->add_resource_format_loader(loader)` (remove it in `uninitialize`).

The `ResourceTextSerializer` text-format registry (`register_format()`) is C++ only: scripts and GDExtension add new formats as a loader/saver pair like above.

Put it in the **engine** when every game should read the format without an addon, or when it must be fast on big files.

## Checklist and common mistakes

- [ ] Loader: `get_recognized_extensions`, `handles_type`, `get_resource_type`, `load`; `recognize_path` only if needed.
- [ ] Saver: `save`, `recognize`, `get_recognized_extensions(resource)`.
- [ ] `r_error` / `r_progress` checked for `nullptr`; success set only at the end.
- [ ] Reads and writes through `FileAccess`.
- [ ] Static `Ref`s, added at startup, removed and unref'd at shutdown.
- [ ] Text format: base classes `ResourceFormat...TextTree`, plus `register_format()` / `unregister_format()`.
- [ ] Tests: load, save, load again (round trip), broken file, wrong type; on `res://` and `user://`.

Typical errors:

- *`load()` returns null without a message* → loader not registered, extension in `get_recognized_extensions()` with a dot or in capitals, or `handles_type()` says no for the type asked.
- *My loader is never used, another one wins* → an earlier loader recognizes the extension too. Narrow it with `recognize_path()` or (carefully) add yours at the front.
- *"Leaked instance" at exit* → `remove_resource_format_*()` or `unref()` missing.
- *Works in the editor, not in the exported game* → the file was imported, so the export contains only the imported version; or a path outside `res://`/`user://` on the Web.

See also: [How to add a module](How-To-Add-A-Module), [How to add an importer](How-To-Add-An-Importer-And-Context-Menu), [Text Serialization](Text-Serialization), [Simple Resource Formats](Simple-Resource-Formats).
