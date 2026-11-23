# Managing file manifests with FilesManifestServer

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Registering and editing a manifest](#registering-and-editing-a-manifest)<br>
5\. [Validating](#validating)<br>
6\. [Watching folders](#watching-folders)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

`FilesManifestServer` keeps [file manifests](07-feature-files-manifest) under names. Mods, user content and level editors register a manifest once, edit it through the server, check it, save it and get notified when files appear in or disappear from its folders. Loading the files stays with `ResourceLoader.load_manifest()` (#7).

## References

- [Class-FilesManifestServer](Class-FilesManifestServer), [Class-FilesManifest](Class-FilesManifest)
- Issue: [#8](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/8)
- Checks: [`08-feature-files-manifest-server/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/08-feature-files-manifest-server) in godot-custom-build-project

## What is not covered

- Loading the resources (`ResourceLoader.load_manifest()`, #7).
- An editor dock.
- OS file watchers: watching polls the folders (see Limitations).

## Registering and editing a manifest

**GDScript**
```gdscript
FilesManifestServer.register_manifest("mods", FilesManifest.new())
FilesManifestServer.add_folder("mods", "user://mods")
FilesManifestServer.add_extension("mods", "tres")
var paths := FilesManifestServer.get_paths("mods")
FilesManifestServer.save_manifest("mods", "user://mods.tres")
```

**C#**
```csharp
FilesManifestServer.RegisterManifest("mods", new FilesManifest());
FilesManifestServer.AddFolder("mods", "user://mods");
FilesManifestServer.AddExtension("mods", "tres");
string[] paths = FilesManifestServer.GetPaths("mods");
FilesManifestServer.SaveManifest("mods", "user://mods.tres");
```

**C++ (GDExtension)**
```cpp
FilesManifestServer *server = FilesManifestServer::get_singleton();
server->register_manifest("mods", memnew(FilesManifest));
server->add_folder("mods", "user://mods");
server->add_extension("mods", "tres");
PackedStringArray paths = server->get_paths("mods");
```

Manifests listed in the project setting `filesystem/manifests/autoload` (name → path of a `FilesManifest`) are registered on first use.

## Validating

`validate()` returns `missing_folders`, `missing_files`, `unknown_extensions` (no loader recognizes them) and `valid`. `create_missing_folders()` creates the folders that are writable.

**GDScript**
```gdscript
var result := FilesManifestServer.validate("mods")
if not result.valid:
	print(result.missing_folders, result.unknown_extensions)
	FilesManifestServer.create_missing_folders("mods")
```

**C#**
```csharp
var result = FilesManifestServer.Validate("mods");
if (!(bool)result["valid"])
    FilesManifestServer.CreateMissingFolders("mods");
```

**C++ (GDExtension)**
```cpp
Dictionary result = FilesManifestServer::get_singleton()->validate("mods");
if (!bool(result["valid"])) {
	FilesManifestServer::get_singleton()->create_missing_folders("mods");
}
```

## Watching folders

**GDScript**
```gdscript
FilesManifestServer.file_added.connect(func(name, path): print("added ", path))
FilesManifestServer.file_removed.connect(func(name, path): print("removed ", path))
FilesManifestServer.watch_interval = 0.5
FilesManifestServer.set_watching("mods", true)
```

**C#**
```csharp
FilesManifestServer.Singleton.FileAdded += (name, path) => GD.Print("added ", path);
FilesManifestServer.Singleton.FileRemoved += (name, path) => GD.Print("removed ", path);
FilesManifestServer.SetWatching("mods", true);
```

**C++ (GDExtension)**
```cpp
FilesManifestServer::get_singleton()->connect("file_added", callable_mp(this, &MyNode::_on_file_added));
FilesManifestServer::get_singleton()->set_watching("mods", true);
```

## Limitations

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | ✔ | `res://` is read-only in exported builds; `user://` and `exec://` folders work. |
| Web | ✔ | Polling needs no threads; files only in `user://` (IndexedDB) and the PCK, no `exec://`. |

- Watching polls the folders every `watch_interval` seconds (default 0.5) on the main thread. With a `SceneTree` this runs automatically; with another `MainLoop`, call `poll()`. Large folders cost one directory listing per poll.
- Use the server from the main thread.
