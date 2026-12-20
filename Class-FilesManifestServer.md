# FilesManifestServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#8](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/8)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Registers, edits, validates, saves and watches file manifests by name.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [file_added(name: `String`, path: `String`)](#file_addedname-string-path-string)<br>
&emsp;4.2\. [file_removed(name: `String`, path: `String`)](#file_removedname-string-path-string)<br>
&emsp;4.3\. [manifest_changed(name: `String`)](#manifest_changedname-string)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [watch_interval](#watch_interval)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_extension](#add_extension)<br>
&emsp;6.2\. [add_file](#add_file)<br>
&emsp;6.3\. [add_folder](#add_folder)<br>
&emsp;6.4\. [create_missing_folders](#create_missing_folders)<br>
&emsp;6.5\. [get_file_paths](#get_file_paths)<br>
&emsp;6.6\. [get_manifest](#get_manifest)<br>
&emsp;6.7\. [get_manifest_names](#get_manifest_names)<br>
&emsp;6.8\. [has_manifest](#has_manifest)<br>
&emsp;6.9\. [is_watching](#is_watching)<br>
&emsp;6.10\. [poll](#poll)<br>
&emsp;6.11\. [refresh](#refresh)<br>
&emsp;6.12\. [register_manifest](#register_manifest)<br>
&emsp;6.13\. [register_manifest_file](#register_manifest_file)<br>
&emsp;6.14\. [remove_extension](#remove_extension)<br>
&emsp;6.15\. [remove_file](#remove_file)<br>
&emsp;6.16\. [remove_folder](#remove_folder)<br>
&emsp;6.17\. [save_manifest](#save_manifest)<br>
&emsp;6.18\. [set_watching](#set_watching)<br>
&emsp;6.19\. [unregister_manifest](#unregister_manifest)<br>
&emsp;6.20\. [validate](#validate)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

`FilesManifestServer` keeps [FilesManifest](Class-FilesManifest) resources under names. Mods, user content and level editors register a manifest once and then edit it through the server (`add_folder()`, `add_extension()`, ...), check it with `validate()`, save it with `save_manifest()` and get its cached file list with `get_file_paths()`. Loading the files is done by [`ResourceLoader.load_manifest()`](Class-ResourceLoader#load_manifest).

Watching (`set_watching()`) polls the folders of a manifest on the main thread every `watch_interval` seconds and emits `file_added` and `file_removed`. It needs no threads and no OS file watchers, so it works the same on all platforms, including the Web export. With a [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html), polling runs automatically; with another [MainLoop](https://docs.godotengine.org/en/stable/classes/class_mainloop.html), call `poll()` yourself.

Manifests listed in `ProjectSettings.filesystem/manifests/autoload` are registered on first use of the server. All paths can use the prefixes of [PathPrefixServer](Class-PathPrefixServer). Use the server from the main thread.
 They are listed in the **Preloads** tab of the Project Settings; see [Startup Preloads](Startup-Preloads).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `float` | [watch_interval](#watch_interval) |  |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Error` | [add_extension](#add_extension)(name: `String`, extension: `String`) |
| 0.1.0 | `Error` | [add_file](#add_file)(name: `String`, path: `String`) |
| 0.1.0 | `Error` | [add_folder](#add_folder)(name: `String`, path: `String`) |
| 0.1.0 | `Error` | [create_missing_folders](#create_missing_folders)(name: `String`) |
| 0.1.0 | `PackedStringArray` | [get_file_paths](#get_file_paths)(name: `String`) |
| 0.1.0 | `FilesManifest` | [get_manifest](#get_manifest)(name: `String`) |
| 0.1.0 | `PackedStringArray` | [get_manifest_names](#get_manifest_names)() |
| 0.1.0 | `bool` | [has_manifest](#has_manifest)(name: `String`) |
| 0.1.0 | `bool` | [is_watching](#is_watching)(name: `String`) |
| 0.1.0 | `void` | [poll](#poll)() |
| 0.1.0 | `Error` | [refresh](#refresh)(name: `String`) |
| 0.1.0 | `Error` | [register_manifest](#register_manifest)(name: `String`, manifest: `FilesManifest`) |
| 0.1.0 | `Error` | [register_manifest_file](#register_manifest_file)(name: `String`, path: `String`) |
| 0.1.0 | `Error` | [remove_extension](#remove_extension)(name: `String`, extension: `String`) |
| 0.1.0 | `Error` | [remove_file](#remove_file)(name: `String`, path: `String`) |
| 0.1.0 | `Error` | [remove_folder](#remove_folder)(name: `String`, path: `String`) |
| 0.1.0 | `Error` | [save_manifest](#save_manifest)(name: `String`, path: `String` = `""`) |
| 0.1.0 | `Error` | [set_watching](#set_watching)(name: `String`, enabled: `bool`) |
| 0.1.0 | `Error` | [unregister_manifest](#unregister_manifest)(name: `String`) |
| 0.1.0 | `FilesManifestValidation` | [validate](#validate)(name: `String`) |

## Signals

### file_added(name: `String`, path: `String`)

Emitted when a file appears in a folder of the watched manifest `name`.

### file_removed(name: `String`, path: `String`)

Emitted when a file disappears from a folder of the watched manifest `name`.

### manifest_changed(name: `String`)

Emitted after the manifest `name` was registered or edited through the server.

## Property Descriptions

### watch_interval
`float` **watch_interval**
- `void set_watch_interval(value: float)`
- `float get_watch_interval()`

Seconds between two automatic polls of the watched folders.

## Method Descriptions

### add_extension
`Error` **add_extension**(name: `String`, extension: `String`)

Adds an extension to the manifest `name` (normalized to lower case with a leading dot). Returns `ERR_ALREADY_EXISTS` if it is already there.

### add_file
`Error` **add_file**(name: `String`, path: `String`)

Adds a single file to the manifest `name`. The path is stored in its canonical form. Returns `ERR_ALREADY_EXISTS` if it is already there.

### add_folder
`Error` **add_folder**(name: `String`, path: `String`)

Adds a folder to the manifest `name`. The path is stored in its canonical form. Returns `ERR_ALREADY_EXISTS` if it is already there.

### create_missing_folders
`Error` **create_missing_folders**(name: `String`)

Creates the folders of the manifest `name` that do not exist. For a wildcard folder ([FilesManifest.folder_paths](Class-FilesManifest#folder_paths)), the part before the first wildcard is created. Read-only paths (such as `res://` in exported builds) are skipped with an error, and `ERR_FILE_NO_PERMISSION` is returned.

### get_file_paths
`PackedStringArray` **get_file_paths**(name: `String`)

Returns the file list of the manifest `name`, in the load order described in [FilesManifest](Class-FilesManifest). The list is cached and rebuilt after every change of the manifest; call `refresh()` to read the folders again.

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

Reads the folders of all watched manifests again and emits `file_added` and `file_removed` for the differences. Called automatically every `watch_interval` seconds when the main loop is a [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html).

### refresh
`Error` **refresh**(name: `String`)

Reads the folders of the manifest `name` again and updates the cached file list. If the manifest is watched, the differences are reported as signals.

### register_manifest
`Error` **register_manifest**(name: `String`, manifest: `FilesManifest`)

Registers `manifest` as `name`. An existing manifest with the same name is replaced (its watching state is kept).

### register_manifest_file
`Error` **register_manifest_file**(name: `String`, path: `String`)

Loads the [FilesManifest](Class-FilesManifest) at `path` and registers it as `name`. `save_manifest()` without a path writes back to this file.

### remove_extension
`Error` **remove_extension**(name: `String`, extension: `String`)

Removes an extension from the manifest `name`. Returns `ERR_DOES_NOT_EXIST` if it is not there.

### remove_file
`Error` **remove_file**(name: `String`, path: `String`)

Removes a single file from the manifest `name`. Returns `ERR_DOES_NOT_EXIST` if it is not there.

### remove_folder
`Error` **remove_folder**(name: `String`, path: `String`)

Removes a folder from the manifest `name`. Returns `ERR_DOES_NOT_EXIST` if it is not there.

### save_manifest
`Error` **save_manifest**(name: `String`, path: `String` = `""`)

Saves the manifest `name` through [ResourceSaver](Class-ResourceSaver) to `path` (`.tres`, `.res`, or `.json`/`.ini` with the text formats). Without `path`, the file it was loaded from or last saved to is used.

### set_watching
`Error` **set_watching**(name: `String`, enabled: `bool`)

Starts or stops watching the folders of the manifest `name`. While watching, added and removed files are reported with `file_added` and `file_removed`.

### unregister_manifest
`Error` **unregister_manifest**(name: `String`)

Removes the manifest registered as `name` from the server. The resource itself is not changed.

### validate
`FilesManifestValidation` **validate**(name: `String`)

Checks the manifest `name` and returns a [FilesManifestValidation](Class-FilesManifestValidation) with the folders and files that do not exist and the extensions no resource loader recognizes. A wildcard folder counts as missing only if the part before its first wildcard does not exist. If no manifest is registered under `name`, an error is printed and the result has `ERR_DOES_NOT_EXIST` as [`FilesManifestValidation.error`](Class-FilesManifestValidation#error).

**GDScript**
```gdscript
var validation := FilesManifestServer.validate("mods")
if not validation.valid:
	print("Missing folders: ", validation.missing_folders)
```

**C#**
```csharp
FilesManifestValidation validation = FilesManifestServer.Validate("mods");
if (!validation.Valid)
{
    GD.Print("Missing folders: ", validation.MissingFolders);
}
```

## Example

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

## Guides

- [Guide: File-Manifests](File-Manifests)
- [Startup preloads](Startup-Preloads)
