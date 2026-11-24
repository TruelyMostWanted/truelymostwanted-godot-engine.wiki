# PckPackageServer

**Inherits:** `Object`

Reads, edits, builds, mounts and unmounts `.pck` files.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [build](#build)<br>
&emsp;5.2\. [get_mounted](#get_mounted)<br>
&emsp;5.3\. [get_pack_of](#get_pack_of)<br>
&emsp;5.4\. [is_main_pack](#is_main_pack)<br>
&emsp;5.5\. [is_mounted](#is_mounted)<br>
&emsp;5.6\. [mount](#mount)<br>
&emsp;5.7\. [open](#open)<br>
&emsp;5.8\. [read_file](#read_file)<br>
&emsp;5.9\. [unmount](#unmount)<br>
&emsp;5.10\. [verify](#verify)
<!-- /toc -->

## Description

`PckPackageServer` is the one place for everything about `.pck` files. It opens a pack and lists its content without mounting it (`open`), reads and verifies single files, builds a new pack from a `PckPackage` (`build`), mounts and unmounts packs, and tells which pack provides a `res://` file (`get_pack_of`). Mods, DLC, patches and level editors use it to inspect and change packs at runtime.

Pack paths can use any path prefix registered with `PathPrefixServer`, for example `exec://mods/a.pck`.

**Encryption keys:** a key is a `String` of 64 hexadecimal characters (256 bits), as used by `PCKPacker`. An empty key means the script encryption key compiled into the engine.

**Platforms:** all methods work on every platform. On Android, iOS and the Web, packs can only be written to `user://`. On the Web, packs are read from the main pack or from `user://` (IndexedDB); files written there are persisted asynchronously.

**GDScript**
```gdscript
# Inspect a pack without mounting it.
var package := PckPackageServer.open("user://mods/level_pack.pck")
for entry in package.get_entries():
	print(entry.path, " ", entry.size)
print(PckPackageServer.read_file(package, "res://levels/readme.txt").get_string_from_utf8())

# Mount it, use it, unmount it.
PckPackageServer.mount("user://mods/level_pack.pck")
print(PckPackageServer.get_pack_of("res://levels/readme.txt")) # user://mods/level_pack.pck
PckPackageServer.unmount("user://mods/level_pack.pck")
```

**C#**
```csharp
// Inspect a pack without mounting it.
PckPackage package = PckPackageServer.Open("user://mods/level_pack.pck");
foreach (Godot.Collections.Dictionary entry in package.GetEntries())
{
    GD.Print(entry["path"], " ", entry["size"]);
}
GD.Print(PckPackageServer.ReadFile(package, "res://levels/readme.txt").GetStringFromUtf8());

// Mount it, use it, unmount it.
PckPackageServer.Mount("user://mods/level_pack.pck");
GD.Print(PckPackageServer.GetPackOf("res://levels/readme.txt")); // user://mods/level_pack.pck
PckPackageServer.Unmount("user://mods/level_pack.pck");
```

**C++ (GDExtension)**
```cpp
PckPackageServer *server = PckPackageServer::get_singleton();
Ref<PckPackage> package = server->open("user://mods/level_pack.pck");
PackedByteArray data = server->read_file(package, "res://levels/readme.txt");
server->mount("user://mods/level_pack.pck");
String pack = server->get_pack_of("res://levels/readme.txt");
server->unmount("user://mods/level_pack.pck");
```

## Tutorials

- [Guide: PCK-Packages](PCK-Packages)

## Methods

| Return | Signature |
|---|---|
| `int` | [build](#build)(package: `PckPackage`, target_path: `String`, key: `String` = "") |
| `PackedStringArray` | [get_mounted](#get_mounted)() const |
| `String` | [get_pack_of](#get_pack_of)(res_path: `String`) const |
| `bool` | [is_main_pack](#is_main_pack)(path: `String`) const |
| `bool` | [is_mounted](#is_mounted)(path: `String`) const |
| `int` | [mount](#mount)(path: `String`, replace_files: `bool` = true, offset: `int` = 0) |
| `PckPackage` | [open](#open)(path: `String`, key: `String` = "", offset: `int` = 0) |
| `PackedByteArray` | [read_file](#read_file)(package: `PckPackage`, path: `String`) |
| `int` | [unmount](#unmount)(path: `String`) |
| `int` | [verify](#verify)(package: `PckPackage`) |

## Signals

**pack_mounted**(path: `String`)

Emitted on the main thread after the pack `path` was mounted with `mount` or `ProjectSettings.load_resource_pack`.

**pack_unmounted**(path: `String`)

Emitted on the main thread after the pack `path` was unmounted with `unmount`.

## Method Descriptions

### build

`int` **build**(package: `PckPackage`, target_path: `String`, key: `String` = "")

Writes `package` as a new pack to `target_path`, using `PCKPacker`. The pack uses the current format, `PckPackage.alignment` and `PckPackage.encrypted_directory`. Encrypted entries stay encrypted and are encrypted again with `key`; an empty `key` uses the key of the package (see `PckPackage.set_key`), or the key compiled into the engine. `ResourceSaver.save(package, "user://x.pck")` calls this method with an empty `key`.

Building onto the pack the package was read from, or onto its `PckPackage.base_pack`, is allowed: the new pack is written to a temporary file first, then replaces the old one. A package that was read from that pack is read again from the new file.

Returns `ERR_BUSY` if `target_path` is mounted (unmount it first), `ERR_FILE_NOT_FOUND` if source files added with `PckPackage.add_file` are missing (all of them are listed in the error, and nothing is written), and `ERR_UNAVAILABLE` if the package has delta patches, which can't be rebuilt.

### get_mounted

`PackedStringArray` **get_mounted**() const

Returns the paths of all mounted packs in mount order: the main pack of the project (also when it is embedded in the executable, or the sparse pack `res://assets.sparsepck` on Android), packs mounted with `mount` and packs loaded with `ProjectSettings.load_resource_pack`. The project folder used by the editor is not a pack and is not listed.

### get_pack_of

`String` **get_pack_of**(res_path: `String`) const

Returns the path of the mounted pack that provides `res_path`, as given to `mount`. If several packs provide the same path, it is the pack whose file is used. Returns an empty `String` if the file does not come from a pack, for example project files in the editor or files inside an Android APK.

### is_main_pack

`bool` **is_main_pack**(path: `String`) const

Returns `true` if `path` is mounted as the main pack of the project. Main packs can't be unmounted.

### is_mounted

`bool` **is_mounted**(path: `String`) const

Returns `true` if the pack `path` is mounted.

### mount

`int` **mount**(path: `String`, replace_files: `bool` = true, offset: `int` = 0)

Mounts the `.pck` or `.zip` file `path` into `res://` and emits `pack_mounted`. If `replace_files` is `true`, files of this pack replace files with the same path from earlier packs. `offset` is the position of the pack inside the file (only for `.pck` files). This is the same as `ProjectSettings.load_resource_pack`, which calls this method.

Returns `ERR_FILE_NOT_FOUND` if the file does not exist and `ERR_FILE_UNRECOGNIZED` if it is not a pack this engine can mount (for example a pack of a newer engine version). These errors are not printed, so that games can probe for optional packs.

**Note:** Encrypted packs are mounted with the script encryption key compiled into the engine.

### open

`PckPackage` **open**(path: `String`, key: `String` = "", offset: `int` = 0)

Reads the header and the file list of the pack `path` and returns them as a `PckPackage`. The pack is not mounted and no file data is read. `key` decrypts an encrypted file list and encrypted files. `offset` is the position of the pack inside the file; with `0`, a pack appended to the end of the file (a self-contained executable) is found as well.

Pack format versions 2 to 4 are read, also from packs written by a newer engine version. Returns `null` and prints an error if the file can't be read, is not a pack, or the key is wrong.

### read_file

`PackedByteArray` **read_file**(package: `PckPackage`, path: `String`)

Returns the data of the file `path` in `package`, decrypted with the key the package was opened with. For files added in memory, returns their pending data. Returns an empty array and prints an error if the file is missing, is a removal entry, or can't be decrypted (wrong key).

### unmount

`int` **unmount**(path: `String`)

Unmounts the pack `path` and emits `pack_unmounted`. Its files disappear from `res://`; files of earlier packs that it replaced are available again, and files it removed come back. The file list is rebuilt from the remaining packs in their mount order, so unmounting takes as long as reading the file lists of all remaining packs.

Returns `ERR_DOES_NOT_EXIST` if the pack is not mounted and `ERR_UNAVAILABLE` for the main pack of the project or if called from another thread than the main thread.

**Note:** Resources that were already loaded from the pack stay valid in memory and in the resource cache; they are not freed. Files that are open stay readable. Don't unmount a pack while a threaded load (see `ResourceLoader.load_threaded_request`) reads from it.

### verify

`int` **verify**(package: `PckPackage`)

Reads every file of `package` from its pack and compares it with the MD5 sum stored in the pack. Returns `OK` if all files match, `ERR_FILE_CORRUPT` for the first file that does not match, or the error of a file that can't be read. Removal entries, delta patches and files added in memory are skipped.
