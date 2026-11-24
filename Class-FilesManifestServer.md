# FilesManifestServer

**Inherits:** `Object`

Registers, edits, validates, saves and watches file manifests by name.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [watch_interval](#watch_interval)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [add_extension](#add_extension)<br>
&emsp;7.2\. [add_file](#add_file)<br>
&emsp;7.3\. [add_folder](#add_folder)<br>
&emsp;7.4\. [create_missing_folders](#create_missing_folders)<br>
&emsp;7.5\. [get_file_paths](#get_file_paths)<br>
&emsp;7.6\. [get_manifest](#get_manifest)<br>
&emsp;7.7\. [get_manifest_names](#get_manifest_names)<br>
&emsp;7.8\. [has_manifest](#has_manifest)<br>
&emsp;7.9\. [is_watching](#is_watching)<br>
&emsp;7.10\. [poll](#poll)<br>
&emsp;7.11\. [refresh](#refresh)<br>
&emsp;7.12\. [register_manifest](#register_manifest)<br>
&emsp;7.13\. [register_manifest_file](#register_manifest_file)<br>
&emsp;7.14\. [remove_extension](#remove_extension)<br>
&emsp;7.15\. [remove_file](#remove_file)<br>
&emsp;7.16\. [remove_folder](#remove_folder)<br>
&emsp;7.17\. [save_manifest](#save_manifest)<br>
&emsp;7.18\. [set_watching](#set_watching)<br>
&emsp;7.19\. [unregister_manifest](#unregister_manifest)<br>
&emsp;7.20\. [validate](#validate)
<!-- /toc -->

## Description

`FilesManifestServer` keeps `FilesManifest` resources under names. Mods, user content and level editors register a manifest once and then edit it through the server (`add_folder`, `add_extension`, ...), check it with `validate` (a [FilesManifestValidation](Class-FilesManifestValidation)), save it with `save_manifest` and get its cached file list with `get_file_paths`. Loading the files is done by `ResourceLoader.load_manifest`.

Watching (`set_watching`) polls the folders of a manifest on the main thread every `watch_interval` seconds and emits `file_added` and `file_removed`. It needs no threads and no OS file watchers, so it works the same on all platforms, including the Web export. With a `SceneTree`, polling runs automatically; with another `MainLoop`, call `poll` yourself.

Manifests listed in `ProjectSettings.filesystem/manifests/autoload` are registered on first use of the server. All paths can use the prefixes of `PathPrefixServer`. Use the server from the main thread.
**GDScript**
```gdscript

var manifest = FilesManifest.new()

FilesManifestServer.register_manifest("mods", manifest)

FilesManifestServer.add_folder("mods", "user://mods")

FilesManifestServer.add_extension("mods", "tres")

FilesManifestServer.file_added.connect(func(name, path): print("New file: ", path))

FilesManifestServer.set_watching("mods", true)

FilesManifestServer.save_manifest("mods", "user://mods.tres")
```

**C#**
```csharp

var manifest = new FilesManifest();

FilesManifestServer.RegisterManifest("mods", manifest);

FilesManifestServer.AddFolder("mods", "user://mods");

FilesManifestServer.AddExtension("mods", "tres");

FilesManifestServer.Singleton.FileAdded += (name, path) => GD.Print("New file: ", path);

FilesManifestServer.SetWatching("mods", true);

FilesManifestServer.SaveManifest("mods", "user://mods.tres");
```

## Tutorials

- [Guide: File-Manifests](File-Manifests)

## Properties

| Type | Name | Default |
|---|---|---|
| `float` | [watch_interval](#watch_interval) | `` |

## Methods

| Return | Signature |
|---|---|
| `int` | [add_extension](#add_extension)(name: `String`, extension: `String`) |
| `int` | [add_file](#add_file)(name: `String`, path: `String`) |
| `int` | [add_folder](#add_folder)(name: `String`, path: `String`) |
| `int` | [create_missing_folders](#create_missing_folders)(name: `String`) |
| `PackedStringArray` | [get_file_paths](#get_file_paths)(name: `String`) |
| `FilesManifest` | [get_manifest](#get_manifest)(name: `String`) |
| `PackedStringArray` | [get_manifest_names](#get_manifest_names)() |
| `bool` | [has_manifest](#has_manifest)(name: `String`) |
| `bool` | [is_watching](#is_watching)(name: `String`) |
| `void` | [poll](#poll)() |
| `int` | [refresh](#refresh)(name: `String`) |
| `int` | [register_manifest](#register_manifest)(name: `String`, manifest: `FilesManifest`) |
| `int` | [register_manifest_file](#register_manifest_file)(name: `String`, path: `String`) |
| `int` | [remove_extension](#remove_extension)(name: `String`, extension: `String`) |
| `int` | [remove_file](#remove_file)(name: `String`, path: `String`) |
| `int` | [remove_folder](#remove_folder)(name: `String`, path: `String`) |
| `int` | [save_manifest](#save_manifest)(name: `String`, path: `String` = "") |
| `int` | [set_watching](#set_watching)(name: `String`, enabled: `bool`) |
| `int` | [unregister_manifest](#unregister_manifest)(name: `String`) |
| `FilesManifestValidation` | [validate](#validate)(name: `String`) |

## Signals

**file_added**(name: `String`, path: `String`)

Emitted when a file appears in a folder of the watched manifest `name`.

**file_removed**(name: `String`, path: `String`)

Emitted when a file disappears from a folder of the watched manifest `name`.

**manifest_changed**(name: `String`)

Emitted after the manifest `name` was registered or edited through the server.

## Property Descriptions

### watch_interval

`float` **watch_interval** = ``

Seconds between two automatic polls of the watched folders.

## Method Descriptions

### add_extension

`int` **add_extension**(name: `String`, extension: `String`)

Adds an extension to the manifest `name` (normalized to lower case with a leading dot). Returns `ERR_ALREADY_EXISTS` if it is already there.

### add_file

`int` **add_file**(name: `String`, path: `String`)

Adds a single file to the manifest `name`. The path is stored in its canonical form. Returns `ERR_ALREADY_EXISTS` if it is already there.

### add_folder

`int` **add_folder**(name: `String`, path: `String`)

Adds a folder to the manifest `name`. The path is stored in its canonical form. Returns `ERR_ALREADY_EXISTS` if it is already there.

### create_missing_folders

`int` **create_missing_folders**(name: `String`)

Creates the folders of the manifest `name` that do not exist. Read-only paths (such as `res://` in exported builds) are skipped with an error, and `ERR_FILE_NO_PERMISSION` is returned.

### get_file_paths

`PackedStringArray` **get_file_paths**(name: `String`)

Returns the file list of the manifest `name`. The list is cached and rebuilt after every change of the manifest; call `refresh` to read the folders again.

### get_manifest

`FilesManifest` **get_manifest**(name: `String`)

Returns the manifest registered as `name`, or `null` with an error.

### get_manifest_names

`PackedStringArray` **get_manifest_names**()

Returns the names of all registered manifests, sorted.

### has_manifest

`bool` **has_manifest**(name: `String`)

Returns `true` if a manifest is registered as `name`.

### is_watching

`bool` **is_watching**(name: `String`)

Returns `true` if the folders of the manifest `name` are watched.

### poll

`void` **poll**()

Reads the folders of all watched manifests again and emits `file_added` and `file_removed` for the differences. Called automatically every `watch_interval` seconds when the main loop is a `SceneTree`.

### refresh

`int` **refresh**(name: `String`)

Reads the folders of the manifest `name` again and updates the cached file list. If the manifest is watched, the differences are reported as signals.

### register_manifest

`int` **register_manifest**(name: `String`, manifest: `FilesManifest`)

Registers `manifest` as `name`. An existing manifest with the same name is replaced (its watching state is kept).

### register_manifest_file

`int` **register_manifest_file**(name: `String`, path: `String`)

Loads the `FilesManifest` at `path` and registers it as `name`. `save_manifest` without a path writes back to this file.

### remove_extension

`int` **remove_extension**(name: `String`, extension: `String`)

Removes an extension from the manifest `name`. Returns `ERR_DOES_NOT_EXIST` if it is not there.

### remove_file

`int` **remove_file**(name: `String`, path: `String`)

Removes a single file from the manifest `name`. Returns `ERR_DOES_NOT_EXIST` if it is not there.

### remove_folder

`int` **remove_folder**(name: `String`, path: `String`)

Removes a folder from the manifest `name`. Returns `ERR_DOES_NOT_EXIST` if it is not there.

### save_manifest

`int` **save_manifest**(name: `String`, path: `String` = "")

Saves the manifest `name` through `ResourceSaver` to `path` (`.tres`, `.res`, or `.json`/`.ini` with the text formats). Without `path`, the file it was loaded from or last saved to is used.

### set_watching

`int` **set_watching**(name: `String`, enabled: `bool`)

Starts or stops watching the folders of the manifest `name`. While watching, added and removed files are reported with `file_added` and `file_removed`.

### unregister_manifest

`int` **unregister_manifest**(name: `String`)

Removes the manifest registered as `name` from the server. The resource itself is not changed.

### validate

`FilesManifestValidation` **validate**(name: `String`)

Checks the manifest `name` and returns a [FilesManifestValidation](Class-FilesManifestValidation) with the folders and files that do not exist and the extensions no resource loader recognizes. If no manifest is registered as `name`, an error is printed and the result has `ERR_DOES_NOT_EXIST` as `error`.
