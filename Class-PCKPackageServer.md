# PCKPackageServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#99](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/99)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads, edits, builds, extracts, mounts and unmounts `.pck` files.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [build_progress(path: `String`, done: `int`, total: `int`)](#build_progresspath-string-done-int-total-int)<br>
&emsp;3.2\. [extract_progress(path: `String`, done: `int`, total: `int`)](#extract_progresspath-string-done-int-total-int)<br>
&emsp;3.3\. [pack_mounted(path: `String`, result: `PCKMountResult`)](#pack_mountedpath-string-result-pckmountresult)<br>
&emsp;3.4\. [pack_unmounted(path: `String`, result: `PCKMountResult`)](#pack_unmountedpath-string-result-pckmountresult)<br>
&emsp;3.5\. [resources_reloaded(paths: `PackedStringArray`)](#resources_reloadedpaths-packedstringarray)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum ExtractPolicy](#enum-extractpolicy)<br>
&emsp;4.2\. [enum ReplacedResources](#enum-replacedresources)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [build](#build)<br>
&emsp;5.2\. [extract](#extract)<br>
&emsp;5.3\. [get_mounted_packs](#get_mounted_packs)<br>
&emsp;5.4\. [get_providing_pack](#get_providing_pack)<br>
&emsp;5.5\. [is_main_pack](#is_main_pack)<br>
&emsp;5.6\. [is_mounted](#is_mounted)<br>
&emsp;5.7\. [mount](#mount)<br>
&emsp;5.8\. [open](#open)<br>
&emsp;5.9\. [read_file](#read_file)<br>
&emsp;5.10\. [unmount](#unmount)<br>
&emsp;5.11\. [verify](#verify)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

`PCKPackageServer` is the one place for everything about `.pck` files. It opens a pack and lists its content without mounting it (`open()`), reads and verifies single files, builds a new pack from a [PCKPackage](Class-PCKPackage) (`build()`), writes the files of a pack into a folder (`extract()`), mounts and unmounts packs, and tells which pack provides a `res://` file (`get_providing_pack()`). Mods, DLC, patches and level editors use it to inspect and change packs at runtime.

**C++ (GDExtension)**
```cpp
PCKPackageServer *server = PCKPackageServer::get_singleton();
Ref<PCKPackage> package = server->open("user://mods/level_pack.pck");
PackedByteArray data = server->read_file(package, "res://levels/readme.txt");
server->mount("user://mods/level_pack.pck");
String pack = server->get_providing_pack("res://levels/readme.txt");
server->unmount("user://mods/level_pack.pck");
```

Pack paths can use any path prefix registered with [PathPrefixServer](Class-PathPrefixServer), for example `exec://mods/a.pck`.

**Encryption keys:** a key is a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) of 64 hexadecimal characters (256 bits), as used by [PCKPacker](https://docs.godotengine.org/en/stable/classes/class_pckpacker.html). An empty key means the script encryption key compiled into the engine.

**Platforms:** all methods work on every platform. On Android, iOS and the Web, packs can only be written to `user://`. On the Web, packs are read from the main pack or from `user://` (IndexedDB); files written there are persisted asynchronously.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Error` | [build](#build)(package: `PCKPackage`, destination_path: `String`, key: `String` = `""`) |
| 0.1.0 | `PCKExtractResult` | [extract](#extract)(package: `PCKPackage`, target_dir: `String`, paths: `PackedStringArray` = `PackedStringArray()`, policy: `ExtractPolicy` = `0`, skip_engine_files: `bool` = `true`) |
| 0.1.0 | `PackedStringArray` | [get_mounted_packs](#get_mounted_packs)() const |
| 0.1.0 | `String` | [get_providing_pack](#get_providing_pack)(res_path: `String`) const |
| 0.1.0 | `bool` | [is_main_pack](#is_main_pack)(path: `String`) const |
| 0.1.0 | `bool` | [is_mounted](#is_mounted)(path: `String`) const |
| 0.1.0 | `Error` | [mount](#mount)(path: `String`, replace_files: `bool` = `true`, offset: `int` = `0`) |
| 0.1.0 | `PCKPackage` | [open](#open)(path: `String`, key: `String` = `""`, offset: `int` = `0`) |
| 0.1.0 | `PackedByteArray` | [read_file](#read_file)(package: `PCKPackage`, path: `String`) |
| 0.1.0 | `Error` | [unmount](#unmount)(path: `String`) |
| 0.1.0 | `Error` | [verify](#verify)(package: `PCKPackage`) |

## Signals

### build_progress(path: `String`, done: `int`, total: `int`)

Emitted by `build()` after each file and removal written to the pack. `path` is the path in the pack (`res://…`), `done` the number of entries written so far and `total` the number of entries. Emitted on the main thread: when `build()` runs on another thread, the signal is deferred.

### extract_progress(path: `String`, done: `int`, total: `int`)

Emitted by `extract()` after each selected file of the pack, whether it was written or not. `path` is the path of the file in the pack (`res://…`), `done` the number of files handled so far and `total` the number of selected files. Emitted on the main thread: when `extract()` runs on another thread, the signal is deferred.

### pack_mounted(path: `String`, result: `PCKMountResult`)

Emitted on the main thread after the pack `path` was mounted with `mount()` or `ProjectSettings.load_resource_pack()`. `result` lists the files the pack added, replaced and removed ([PCKMountResult](Class-PCKMountResult)). The lists are collected while the pack is read, so the signal costs no second scan. Cached resources of replaced files are already handled (see `application/packs/replaced_resources`).

### pack_unmounted(path: `String`, result: `PCKMountResult`)

Emitted on the main thread after the pack `path` was unmounted with `unmount()`. `result` lists the files that disappeared ([`PCKMountResult.removed_files`](Class-PCKMountResult#removed_files)) and the files that an earlier pack or a removal of the unmounted pack gave back ([`PCKMountResult.restored_files`](Class-PCKMountResult#restored_files)).

### resources_reloaded(paths: `PackedStringArray`)

Emitted on the main thread, right after `pack_mounted` or `pack_unmounted`, when cached resources were reloaded or evicted because a pack changed their file. `paths` are the `res://` paths of these resources. Not emitted when `application/packs/replaced_resources` is `Keep` or no replaced file was cached.

## Enumerations

### enum ExtractPolicy

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `EXTRACT_SKIP` | 0 | `extract()` leaves files that already exist in the target folder unchanged and lists them in [`PCKExtractResult.skipped`](Class-PCKExtractResult#skipped). |
| 0.1.0 | `EXTRACT_OVERWRITE` | 1 | `extract()` overwrites files that already exist in the target folder. |
| 0.1.0 | `EXTRACT_RENAME` | 2 | `extract()` writes files that already exist in the target folder under a free name (`a_2.txt`, `a_3.txt`, …) and lists them in [`PCKExtractResult.renamed`](Class-PCKExtractResult#renamed). |

### enum ReplacedResources

Values of the project setting `application/packs/replaced_resources`.

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `REPLACED_KEEP` | 0 | Cached resources keep their old content when a pack replaces their file. |
| 0.3.0 | `REPLACED_RELOAD` | 1 | Cached resources are reloaded in place with `Resource.reload_from_file()` (default). |
| 0.3.0 | `REPLACED_EVICT` | 2 | Cached resources are removed from the cache (their path is cleared), so the next `ResourceLoader.load()` reads the new file. |

## Method Descriptions

### build
`Error` **build**(package: `PCKPackage`, destination_path: `String`, key: `String` = `""`)

Writes `package` as a new pack to `destination_path`, using [PCKPacker](https://docs.godotengine.org/en/stable/classes/class_pckpacker.html). The pack uses the current format, [`PCKPackage.alignment`](Class-PCKPackage#alignment) and [`PCKPackage.encrypted_directory`](Class-PCKPackage#encrypted_directory). Encrypted entries stay encrypted and are encrypted again with `key`; an empty `key` uses the key of the package (see [`PCKPackage.set_key()`](Class-PCKPackage#set_key)), or the key compiled into the engine. `ResourceSaver.save(package, "user://x.pck")` calls this method with an empty `key`.

Building onto the pack the package was read from, or onto its [`PCKPackage.base_pack`](Class-PCKPackage#base_pack), is allowed: the new pack is written to a temporary file first, then replaces the old one. A package that was read from that pack is read again from the new file.

Returns `ERR_BUSY` if `destination_path` is mounted (unmount it first), `ERR_FILE_NOT_FOUND` if source files added with [`PCKPackage.add_file()`](Class-PCKPackage#add_file) are missing (all of them are listed in the error, and nothing is written), and `ERR_UNAVAILABLE` if the package has delta patches, which can't be rebuilt.

### extract
`PCKExtractResult` **extract**(package: `PCKPackage`, target_dir: `String`, paths: `PackedStringArray` = `PackedStringArray()`, policy: `ExtractPolicy` = `0`, skip_engine_files: `bool` = `true`)

Writes the files of `package` into the folder `target_dir`, keeping their paths: `res://levels/a.tscn` becomes `target_dir/levels/a.tscn`. Missing folders are created. The pack does not need to be mounted. Returns a [PCKExtractResult](Class-PCKExtractResult) that lists the written, skipped, renamed and not editable files, the dropped UIDs and the errors. `extract_progress` is emitted after each file.

`paths` selects the files to extract; an empty array extracts all files. Each entry is a file path, a folder (every file below it, for example `"res://levels/"`) or a pattern with `*` and `?` (see `String.match()`), with or without `res://`. The `.import` and `.uid` files of a selected file are selected with it.

`policy` decides what happens to files that already exist in `target_dir`: they are skipped (`EXTRACT_SKIP`), overwritten (`EXTRACT_OVERWRITE`) or the file is written under a free name like `a_2.tscn` (`EXTRACT_RENAME`). `.import` and `.uid` files follow the file they belong to: `icon.png.import` is skipped, overwritten or renamed to `icon_2.png.import` together with `icon.png`.

With `skip_engine_files`, files that can't be used as sources are left out: everything below `.godot/`, `.import` and `.uid` files whose source file is not extracted, removal entries, and `project.binary`, `.remap` files and delta patches, which are listed in [`PCKExtractResult.not_editable`](Class-PCKExtractResult#not_editable). Exported packs contain imported and converted files instead of the sources, so for them extracting is a best-effort copy of the data; packs built from a [PCKPackage](Class-PCKPackage) description with source files are extracted completely.

**UIDs:** a UID from a `.uid` file, from the `uid="…"` attribute of a `.tscn` or `.tres` header, from an `.import` file or from a binary `.scn`/`.res` file is kept if no other file uses it, and is registered with [ResourceUID](https://docs.godotengine.org/en/stable/classes/class_resourceuid.html) at once, so `uid://` paths of the extracted files work before the next editor scan. A UID that already belongs to another file is dropped and listed in [`PCKExtractResult.dropped_uids`](Class-PCKExtractResult#dropped_uids): the `.uid` file is not written, the attribute is removed from text resources and `.import` files (the editor assigns a new UID on the next scan), and binary resources get a new UID.

**GDScript**
```gdscript
var package := PCKPackageServer.open("user://downloads/mod.pck")
var result := PCKPackageServer.extract(package, "user://mods/my_mod", [], PCKPackageServer.EXTRACT_OVERWRITE)
if not result.is_ok():
    push_error("\n".join(result.errors))
print("%d files written" % result.written.size())
```

**C#**
```csharp
PckPackage package = PckPackageServer.Open("user://downloads/mod.pck");
PckExtractResult result = PckPackageServer.Extract(package, "user://mods/my_mod", [], PckPackageServer.ExtractPolicy.Overwrite);
if (!result.IsOk())
{
    GD.PushError(string.Join("\n", result.Errors));
}
GD.Print($"{result.Written.Length} files written");
```

**Platforms:** works on every platform. `res://` is writable only in the editor; exported games, Android and iOS extract into `user://`. On the Web, files in `user://` are persisted to IndexedDB asynchronously; one file at a time is held in memory.

### get_mounted_packs
`PackedStringArray` **get_mounted_packs**() const

Returns the paths of all mounted packs in mount order: the main pack of the project (also when it is embedded in the executable, or the sparse pack `res://assets.sparsepck` on Android), packs mounted with `mount()` and packs loaded with `ProjectSettings.load_resource_pack()`. The project folder used by the editor is not a pack and is not listed.

### get_providing_pack
`String` **get_providing_pack**(res_path: `String`) const

Returns the path of the mounted pack that provides `res_path`, as given to `mount()`. If several packs provide the same path, it is the pack whose file is used. Returns an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) if the file does not come from a pack, for example project files in the editor or files inside an Android APK.

### is_main_pack
`bool` **is_main_pack**(path: `String`) const

Returns `true` if `path` is mounted as the main pack of the project. Main packs can't be unmounted.

### is_mounted
`bool` **is_mounted**(path: `String`) const

Returns `true` if the pack `path` is mounted.

### mount
`Error` **mount**(path: `String`, replace_files: `bool` = `true`, offset: `int` = `0`)

Mounts the `.pck` or `.zip` file `path` into `res://` and emits `pack_mounted`. If `replace_files` is `true`, files of this pack replace files with the same path from earlier packs. `offset` is the position of the pack inside the file (only for `.pck` files). This is the same as `ProjectSettings.load_resource_pack()`, which calls this method.

Returns `ERR_FILE_NOT_FOUND` if the file does not exist and `ERR_FILE_UNRECOGNIZED` if it is not a pack this engine can mount (for example a pack of a newer engine version). These errors are not printed, so that games can probe for optional packs.

Returns `ERR_CYCLIC_LINK` and prints an error if `replace_files` is `true` and `path` is a `res://` path that the pack itself contains: the pack would replace itself, and every later open of the pack would read from it again.

**Note:** Encrypted packs are mounted with the script encryption key compiled into the engine.

### open
`PCKPackage` **open**(path: `String`, key: `String` = `""`, offset: `int` = `0`)

Reads the header and the file list of the pack `path` and returns them as a [PCKPackage](Class-PCKPackage). The pack is not mounted and no file data is read. `key` decrypts an encrypted file list and encrypted files. `offset` is the position of the pack inside the file; with `0`, a pack appended to the end of the file (a self-contained executable) is found as well.

Pack format versions 2 to 4 are read, also from packs written by a newer engine version. Returns `null` and prints an error if the file can't be read, is not a pack, or the key is wrong.

### read_file
`PackedByteArray` **read_file**(package: `PCKPackage`, path: `String`)

Returns the data of the file `path` in `package`, decrypted with the key the package was opened with. For files added in memory, returns their pending data. Returns an empty array and prints an error if the file is missing, is a removal entry, or can't be decrypted (wrong key).

### unmount
`Error` **unmount**(path: `String`)

Unmounts the pack `path` and emits `pack_unmounted`. Its files disappear from `res://`; files of earlier packs that it replaced are available again, and files it removed come back. The file list is rebuilt from the remaining packs in their mount order, so unmounting takes as long as reading the file lists of all remaining packs.

Returns `ERR_DOES_NOT_EXIST` if the pack is not mounted and `ERR_UNAVAILABLE` for the main pack of the project or if called from another thread than the main thread.

**Note:** Resources that were already loaded from the pack stay valid in memory and in the resource cache; they are not freed. Files that are open stay readable. Don't unmount a pack while a threaded load (see [`ResourceLoader.load_threaded_request()`](Class-ResourceLoader#load_threaded_request)) reads from it.

### verify
`Error` **verify**(package: `PCKPackage`)

Reads every file of `package` from its pack and compares it with the MD5 sum stored in the pack. Returns `OK` if all files match, `ERR_FILE_CORRUPT` for the first file that does not match, or the error of a file that can't be read. Removal entries, delta patches and files added in memory are skipped.

## Example

**GDScript**
```gdscript
# Inspect a pack without mounting it.
var package := PCKPackageServer.open("user://mods/level_pack.pck")
for entry in package.get_entries():
	print(entry.destination_path, " ", entry.size)
print(PCKPackageServer.read_file(package, "res://levels/readme.txt").get_string_from_utf8())

# Mount it, use it, unmount it.
PCKPackageServer.mount("user://mods/level_pack.pck")
print(PCKPackageServer.get_providing_pack("res://levels/readme.txt")) # user://mods/level_pack.pck
PCKPackageServer.unmount("user://mods/level_pack.pck")
```

**C#**
```csharp
// Inspect a pack without mounting it.
PckPackage package = PckPackageServer.Open("user://mods/level_pack.pck");
foreach (PckPackageEntry entry in package.GetEntries())
{
    GD.Print(entry.DestinationPath, " ", entry.Size);
}
GD.Print(PckPackageServer.ReadFile(package, "res://levels/readme.txt").GetStringFromUtf8());

// Mount it, use it, unmount it.
PckPackageServer.Mount("user://mods/level_pack.pck");
GD.Print(PckPackageServer.GetProvidingPack("res://levels/readme.txt")); // user://mods/level_pack.pck
PckPackageServer.Unmount("user://mods/level_pack.pck");
```

## Guides

- [Guide: PCK-Packages](PCK-Packages)
