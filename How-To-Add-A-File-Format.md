# How to add a file format

When you call `load("res://song.wav")` or `ResourceSaver.save(res, "user://data.toml")`, Godot asks a list of **loaders** and **savers**: "can you read or write this?". Adding a file format means adding a loader and/or a saver to that list. Models to copy: **WAV at runtime** ([Audio Files](Audio-Files)) and **TOML** ([TOML](TOML)).

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [How it works](#how-it-works)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Naming](#naming)<br>
5\. [Step 1: The loader](#step-1-the-loader)<br>
6\. [Step 2: The saver](#step-2-the-saver)<br>
7\. [Step 3: Error codes](#step-3-error-codes)<br>
8\. [Step 4: Register it](#step-4-register-it)<br>
9\. [Step 5: Text formats, the shortcut](#step-5-text-formats-the-shortcut)<br>
10\. [Watch out](#watch-out)<br>
11\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
12\. [Checklist](#checklist)
<!-- /toc -->

## At a glance

1. Write a `ResourceFormatLoader` (file -> `Resource`) and a `ResourceFormatSaver` (`Resource` -> file).
2. Tell the loader which extensions and types it handles.
3. Read and write only through `FileAccess`; return clear error codes.
4. Keep the parsing in the resource class, not in the loader.
5. Register both in static `Ref`s at startup; remove them at shutdown.
6. A text format? Use the tree base classes and `ResourceTextSerializer`.
7. Test: load, save, load again, broken file.

## How it works

| Class | Job | Called by |
|---|---|---|
| `ResourceFormatLoader` | file -> `Resource` | `load()`, `ResourceLoader.load()`, `preload`, scenes |
| `ResourceFormatSaver` | `Resource` -> file | `ResourceSaver.save()`, editor Save |

- For a path, `ResourceLoader` asks the loaders in order and takes the first that **recognizes** it (extension, and type if asked). Savers work the same.
- Text formats have a second registry here: `ResourceTextSerializer.serialize(resource, format)`. A module registers a write and a parse function per `Format`. That is how JSON, TOML, YAML work through one API.
- **Importers** (`EditorImportPlugin`) are different: they convert in the editor into `.godot/imported/`. A loader also works at runtime on any path (`user://`, mods). See [How to add an importer](How-To-Add-An-Importer-And-Context-Menu).

## Where the files go

| What | Where |
|---|---|
| Format of a core type | [`core/io/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/core/io), e.g. `resource_format_text_data.*` |
| Format of a scene type | next to the type, `<type>_resource_format.*`, e.g. [`scene/resources/audio/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/scene/resources/audio) |
| Format of a module | `modules/<name>/resource_format_<name>.*`, e.g. [`modules/toml/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules/toml) |
| Registration | the matching `register_*_types.cpp` or the module `register_types.cpp` |

## Naming

- `ResourceFormatLoader<What>` and `ResourceFormatSaver<What>`: `ResourceFormatLoaderAudioStreamWAV`, `ResourceFormatSaverResourceTOML`.
- Both in one file pair.
- Use `GDSOFTCLASS`, not `GDCLASS`: loaders are internal helpers, scripts do not see them.

## Step 1: The loader

- Header, in [`audio_stream_wav_resource_format.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/resources/audio/audio_stream_wav_resource_format.h):

<!-- embed: scene/resources/audio/audio_stream_wav_resource_format.h#L39-L50 -->
```cpp
class ResourceFormatLoaderAudioStreamWAV : public ResourceFormatLoader {
    GDSOFTCLASS(ResourceFormatLoaderAudioStreamWAV, ResourceFormatLoader);

public:
    virtual Ref<Resource> load(const String &p_path, const String &p_original_path = "", Error *r_error = nullptr, bool p_use_sub_threads = false, float *r_progress = nullptr, CacheMode p_cache_mode = CACHE_MODE_REUSE) override;
    virtual void get_recognized_extensions(List<String> *p_extensions) const override;
    // Narrows the extension list: imported paths are not recognized, so the importer keeps precedence.
    // The loader still recognizes paths by extension only, so it stays in ResourceLoader's extension index.
    virtual bool recognize_path(const String &p_path, const String &p_for_type = String()) const override;
    virtual bool handles_type(const String &p_type) const override;
    virtual String get_resource_type(const String &p_path) const override;
};
```
<sub>[`scene/resources/audio/audio_stream_wav_resource_format.h`, lines 39–50](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/resources/audio/audio_stream_wav_resource_format.h#L39-L50)</sub>
<!-- /embed -->

- Four small methods tell `ResourceLoader` what you can do. Add `recognize_path()` only if the extension is not enough (here: leave imported files to the importer).

<!-- embed: scene/resources/audio/audio_stream_wav_resource_format.cpp#L90-L111 -->
```cpp
void ResourceFormatLoaderAudioStreamWAV::get_recognized_extensions(List<String> *p_extensions) const {
    p_extensions->push_back("wav");
}

bool ResourceFormatLoaderAudioStreamWAV::recognize_path(const String &p_path, const String &p_for_type) const {
    if (!ResourceFormatLoader::recognize_path(p_path, p_for_type)) {
        return false;
    }
    // Imported WAV files are loaded by ResourceFormatImporter (same rule as the other source formats).
    return !is_imported_path(p_path);
}

bool ResourceFormatLoaderAudioStreamWAV::handles_type(const String &p_type) const {
    return ClassDB::is_parent_class("AudioStreamWAV", p_type);
}

String ResourceFormatLoaderAudioStreamWAV::get_resource_type(const String &p_path) const {
    if (p_path.get_extension().to_lower() != "wav" || is_imported_path(p_path)) {
        return String();
    }
    return "AudioStreamWAV";
}
```
<sub>[`scene/resources/audio/audio_stream_wav_resource_format.cpp`, lines 90–111](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/resources/audio/audio_stream_wav_resource_format.cpp#L90-L111)</sub>
<!-- /embed -->

- `load()` itself:

<!-- embed: scene/resources/audio/audio_stream_wav_resource_format.cpp#L63-L88 -->
```cpp
Ref<Resource> ResourceFormatLoaderAudioStreamWAV::load(const String &p_path, const String &p_original_path, Error *r_error, bool p_use_sub_threads, float *r_progress, CacheMode p_cache_mode) {
    if (r_error) {
        *r_error = ERR_FILE_CANT_OPEN;
    }

    Error err = OK;
    const Vector<uint8_t> data = FileAccess::get_file_as_bytes(p_path, &err);
    ERR_FAIL_COND_V_MSG(err != OK || data.is_empty(), Ref<Resource>(), vformat("Cannot read WAV file: %s.", p_path));

    // Default options of the importer: no compression, loop mode from the file, no trim or normalize.
    Ref<AudioStreamWAV> stream = AudioStreamWAV::load_from_buffer(data, Dictionary());
    if (stream.is_null()) {
        if (r_error) {
            *r_error = ERR_FILE_CORRUPT;
        }
        ERR_FAIL_V_MSG(Ref<Resource>(), vformat("Cannot load WAV file: %s.", p_path));
    }

    if (r_progress) {
        *r_progress = 1.0f;
    }
    if (r_error) {
        *r_error = OK;
    }
    return stream;
}
```
<sub>[`scene/resources/audio/audio_stream_wav_resource_format.cpp`, lines 63–88](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/resources/audio/audio_stream_wav_resource_format.cpp#L63-L88)</sub>
<!-- /embed -->

- `r_error` and `r_progress` may be `nullptr`: check before writing.
- Assume failure first, say **why** it failed, set `OK` only at the very end.
- Read through `FileAccess`, never `fopen`. Then `res://`, `user://`, PCK and our [path prefixes](Path-Prefixes) work on every platform, also the Web.
- Parsing belongs in the **resource class** (`AudioStreamWAV::load_from_buffer()`). Games can then parse from memory, and the loader stays tiny.

## Step 2: The saver

- Every failure has a message that says what went wrong **and** what is possible.

<!-- embed: scene/resources/audio/audio_stream_wav_resource_format.cpp#L120-L140 -->
```cpp
Error ResourceFormatSaverAudioStreamWAV::save(const Ref<Resource> &p_resource, const String &p_path, uint32_t p_flags) {
    Ref<AudioStreamWAV> stream = p_resource;
    ERR_FAIL_COND_V(stream.is_null(), ERR_INVALID_PARAMETER);
    ERR_FAIL_COND_V_MSG(p_path.get_extension().to_lower() != "wav", ERR_FILE_UNRECOGNIZED, vformat("Cannot save AudioStreamWAV to %s: only .wav files are supported.", p_path));
    ERR_FAIL_COND_V_MSG(!_can_save_format(stream.ptr()), ERR_UNAVAILABLE, vformat("Cannot save AudioStreamWAV to %s: only 8-bit and 16-bit PCM data can be written (not IMA ADPCM or QOA).", p_path));
    // A WAV file without samples cannot be loaded again.
    ERR_FAIL_COND_V_MSG(stream->get_data().is_empty(), ERR_INVALID_DATA, vformat("Cannot save an empty AudioStreamWAV to %s.", p_path));

    return stream->save_to_wav(p_path);
}

void ResourceFormatSaverAudioStreamWAV::get_recognized_extensions(const Ref<Resource> &p_resource, List<String> *p_extensions) const {
    const AudioStreamWAV *stream = Object::cast_to<AudioStreamWAV>(*p_resource);
    if (stream != nullptr && _can_save_format(stream)) {
        p_extensions->push_back("wav");
    }
}

bool ResourceFormatSaverAudioStreamWAV::recognize(const Ref<Resource> &p_resource) const {
    return Object::cast_to<AudioStreamWAV>(*p_resource) != nullptr;
}
```
<sub>[`scene/resources/audio/audio_stream_wav_resource_format.cpp`, lines 120–140](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/resources/audio/audio_stream_wav_resource_format.cpp#L120-L140)</sub>
<!-- /embed -->

## Step 3: Error codes

| Code | Meaning |
|---|---|
| `OK` | done |
| `ERR_FILE_CANT_OPEN` / `ERR_FILE_NOT_FOUND` | file cannot be read |
| `ERR_FILE_CORRUPT` | file is there but broken |
| `ERR_FILE_UNRECOGNIZED` | not my format (another loader may try; do not print) |
| `ERR_INVALID_PARAMETER` | wrong resource type passed in |
| `ERR_INVALID_DATA` | resource cannot be written as it is (e.g. empty) |
| `ERR_UNAVAILABLE` | not supported (or the module is off) |

## Step 4: Register it

- Loaders and savers live in **static `Ref`s**, added at startup, removed at shutdown. WAV in [`scene/register_scene_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/register_scene_types.cpp):

<!-- embed: scene/register_scene_types.cpp#L417-L418 -->
```cpp
static Ref<ResourceFormatSaverAudioStreamWAV> resource_saver_audio_stream_wav;
static Ref<ResourceFormatLoaderAudioStreamWAV> resource_loader_audio_stream_wav;
```
<sub>[`scene/register_scene_types.cpp`, lines 417–418](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/register_scene_types.cpp#L417-L418)</sub>
<!-- /embed -->

<!-- embed: scene/register_scene_types.cpp#L1151-L1158 -->
```cpp
if constexpr (GD_IS_CLASS_ENABLED(AudioStreamWAV)) {
    // Not at the front: ResourceFormatImporter keeps precedence for imported WAV files.
    resource_saver_audio_stream_wav.instantiate();
    ResourceSaver::add_resource_format_saver(resource_saver_audio_stream_wav);

    resource_loader_audio_stream_wav.instantiate();
    ResourceLoader::add_resource_format_loader(resource_loader_audio_stream_wav);
}
```
<sub>[`scene/register_scene_types.cpp`, lines 1151–1158](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/register_scene_types.cpp#L1151-L1158)</sub>
<!-- /embed -->

<!-- embed: scene/register_scene_types.cpp#L1493-L1499 -->
```cpp
if constexpr (GD_IS_CLASS_ENABLED(AudioStreamWAV)) {
    ResourceSaver::remove_resource_format_saver(resource_saver_audio_stream_wav);
    resource_saver_audio_stream_wav.unref();

    ResourceLoader::remove_resource_format_loader(resource_loader_audio_stream_wav);
    resource_loader_audio_stream_wav.unref();
}
```
<sub>[`scene/register_scene_types.cpp`, lines 1493–1499](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/register_scene_types.cpp#L1493-L1499)</sub>
<!-- /embed -->

- `add_resource_format_loader(loader, true)` puts it **at the front**. Do that only to win against an existing loader of the same extension.
- `GD_IS_CLASS_ENABLED(...)` skips the format when the class is disabled in a slim build.
- In a module the same goes into `register_types.cpp` at the scene level ([How to add a module](How-To-Add-A-Module#step-4-register_typescpp)).

## Step 5: Text formats, the shortcut

- For a **text** format that stores any resource as a tree (JSON, INI, TOML, YAML) you do not write `load()` and `save()`. Inherit the base classes and implement a few small methods. All of TOML:

<!-- embed: modules/toml/resource_format_toml.h#L36-L51 -->
```cpp
class ResourceFormatLoaderResourceTOML : public ResourceFormatLoaderTextTree {
    GDSOFTCLASS(ResourceFormatLoaderResourceTOML, ResourceFormatLoaderTextTree);

protected:
    virtual String _get_extension() const override { return "toml"; }
    virtual Error _parse_text(const String &p_text, const String &p_type_hint, Ref<Resource> &r_resource, String &r_error) const override;
    virtual String _get_marker_type(const String &p_text) const override;
};

class ResourceFormatSaverResourceTOML : public ResourceFormatSaverTextTree {
    GDSOFTCLASS(ResourceFormatSaverResourceTOML, ResourceFormatSaverTextTree);

protected:
    virtual String _get_extension() const override { return "toml"; }
    virtual Error _write_text(const Ref<Resource> &p_resource, String &r_text, String &r_error) const override;
};
```
<sub>[`modules/toml/resource_format_toml.h`, lines 36–51](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/modules/toml/resource_format_toml.h#L36-L51)</sub>
<!-- /embed -->

- The base class does file reading, type detection and errors:

<!-- embed: core/io/resource_format_text_tree.h#L40-L74 -->
```cpp
class ResourceFormatLoaderTextTree : public ResourceFormatLoader {
    GDSOFTCLASS(ResourceFormatLoaderTextTree, ResourceFormatLoader);

public:
    // Bytes read to find the type marker of a file.
    static constexpr int MARKER_HEAD_SIZE = 4096;

protected:
    virtual String _get_extension() const = 0;
    // Returns ERR_FILE_UNRECOGNIZED (without printing) if the file is not a resource file of this format and another loader may take it.
    virtual Error _parse_text(const String &p_text, const String &p_type_hint, Ref<Resource> &r_resource, String &r_error) const = 0;
    // Type stored in the file, or an empty string. `p_text` is only the head of the file (MARKER_HEAD_SIZE
    // bytes): the type marker must be written at the start of the file.
    virtual String _get_marker_type(const String &p_text) const { return String(); }
    // False for formats without a type marker (CSV): the type then comes only from the type hint of load().
    virtual bool _has_type_marker() const { return true; }

    // The first MARKER_HEAD_SIZE bytes of a file as text (a code point cut at the end is dropped).
    static String _read_head(const String &p_path);
    // The value of the first `$type` key in `p_head` (JSON, INI, TOML, YAML), if it names a Resource class.
    static String _scan_key_marker(const String &p_head);
    String _get_file_type(const String &p_path, String *r_script_class) const;

public:
    virtual Ref<Resource> load(const String &p_path, const String &p_original_path = "", Error *r_error = nullptr, bool p_use_sub_threads = false, float *r_progress = nullptr, CacheMode p_cache_mode = CACHE_MODE_REUSE) override;
    virtual void get_recognized_extensions(List<String> *p_extensions) const override;
    virtual bool recognize_path(const String &p_path, const String &p_for_type = String()) const override;
    virtual bool handles_type(const String &p_type) const override;
    virtual String get_resource_type(const String &p_path) const override;
    virtual String get_resource_script_class(const String &p_path) const override;

    // Text files that players edit: no `*.uid` files next to them.
    virtual ResourceUID::ID get_resource_uid(const String &p_path) const override { return ResourceUID::INVALID_ID; }
    virtual bool has_custom_uid_support() const override { return true; }
};
```
<sub>[`core/io/resource_format_text_tree.h`, lines 40–74](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/io/resource_format_text_tree.h#L40-L74)</sub>
<!-- /embed -->

- Return `ERR_FILE_UNRECOGNIZED` from `_parse_text()` (no print) when the file is not yours.
- Register the format with the text registry too, so `ResourceTextSerializer.serialize(res, FORMAT_TOML)` works:

<!-- embed: modules/toml/register_types.cpp#L100 -->
```cpp
ResourceTextSerializer::register_format(ResourceTextSerializer::FORMAT_TOML, &TOML::write_resource, &_parse_toml_format);
```
<sub>[`modules/toml/register_types.cpp`, line 100](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/modules/toml/register_types.cpp#L100)</sub>
<!-- /embed -->

<!-- embed: modules/toml/register_types.cpp#L108 -->
```cpp
ResourceTextSerializer::unregister_format(ResourceTextSerializer::FORMAT_TOML);
```
<sub>[`modules/toml/register_types.cpp`, line 108](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/modules/toml/register_types.cpp#L108)</sub>
<!-- /embed -->

- A **new** built-in text format needs a new value in the `ResourceTextSerializer::Format` enum: at the end, never renumbered. Without the module it returns `ERR_UNAVAILABLE`. User side: [Text Serialization](Text-Serialization).

## Watch out

- Read and write through `FileAccess`, so every path kind works everywhere.
- Parsing in the resource class; the loader only connects it.
- Clear codes and messages; `ERR_FILE_UNRECOGNIZED` silently for foreign files.
- Imported files stay with the importer (`recognize_path()` like WAV).
- Text formats: one API shape: `parse(text)`, `stringify(data)`, `serialize(resource)`, `deserialize(text)` ([`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md), "Textformate").
- `load()` returns null without a message -> not registered, extension with a dot or capitals, or `handles_type()` says no.
- My loader is never used -> an earlier loader recognizes the extension too. Narrow it with `recognize_path()` or (carefully) add yours at the front.
- "Leaked instance" at exit -> `remove_resource_format_*()` or `unref()` missing.
- Works in the editor, not in the export -> the file was imported (the export has only the imported version), or the path is outside `res://` / `user://` on the Web.

## From GDScript, C# or GDExtension?

Yes. A loader or saver with a **global class name** registers itself when the project starts.

- **GDScript:** `@tool`, `class_name`, `extends ResourceFormatLoader`; override `_get_recognized_extensions()`, `_handles_type()`, `_get_resource_type()`, `_load()`. Return an `Error` to fail.
- **C#:** `[Tool, GlobalClass]`, `partial class : ResourceFormatSaver`; override `_GetRecognizedExtensions()`, `_Recognize()`, `_Save()`.
- **GDExtension (C++):** subclass the `godot_cpp` classes, override the same underscore methods, and call `ResourceLoader::get_singleton()->add_resource_format_loader(loader)` in `initialize` (remove in `uninitialize`).
- The `ResourceTextSerializer` registry (`register_format()`) is C++ in the engine only. Scripts and GDExtension add formats as a loader/saver pair.
- Put it in the **engine** when every game should read the format without an addon, or when it must be fast on big files.

## Checklist

- [ ] Loader: `get_recognized_extensions`, `handles_type`, `get_resource_type`, `load`; `recognize_path` only if needed.
- [ ] Saver: `save`, `recognize`, `get_recognized_extensions(resource)`.
- [ ] `r_error` / `r_progress` null-checked; success set last.
- [ ] Only `FileAccess`.
- [ ] Static `Ref`s: added at startup, removed and unref'd at shutdown.
- [ ] Text format: tree base classes plus `register_format()` / `unregister_format()`.
- [ ] Tests: load, save, load again, broken file, wrong type; on `res://` and `user://` ([How to test and check](How-To-Test-And-Check)).

See also: [How to add a module](How-To-Add-A-Module), [How to add an importer](How-To-Add-An-Importer-And-Context-Menu), [Text Serialization](Text-Serialization), [Simple Resource Formats](Simple-Resource-Formats).
