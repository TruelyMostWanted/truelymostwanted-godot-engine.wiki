# Reading, building, mounting and unmounting packs with PckPackageServer

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Opening a pack without mounting it](#opening-a-pack-without-mounting-it)<br>
5\. [Editing and building a pack](#editing-and-building-a-pack)<br>
6\. [Mounting and unmounting](#mounting-and-unmounting)<br>
7\. [Which pack provides a file](#which-pack-provides-a-file)<br>
8\. [Encrypted packs](#encrypted-packs)<br>
9\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

`PckPackageServer` is the one place for `.pck` files. It opens a pack and lists its files without mounting it, reads and verifies single files, edits the file list in memory (`PckPackage`), builds a new pack, mounts and unmounts packs, and tells which pack provides a `res://` file. Mods, DLC, patches and level editors need exactly this.

Before, mounting was `ProjectSettings.load_resource_pack()` (no unmount, no list), writing was `PCKPacker` (no reading), and reading happened only inside the engine. Both old APIs keep working: `load_resource_pack()` now calls `PckPackageServer.mount()`, and `build()` uses `PCKPacker`.

## References

- [Class-PckPackageServer](Class-PckPackageServer), [Class-PckPackage](Class-PckPackage)
- Issue: [#10](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/10)
- Checks: [`10-feature-pck-package-server/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/10-feature-pck-package-server) in godot-custom-build-project
- Path prefixes for pack paths: [03-feature-path-prefix-server](03-feature-path-prefix-server)

## What is not covered

- Metadata, versions and dependencies between packs (content packages).
- An editor UI.
- Mounting encrypted packs with a key other than the one compiled into the engine.

## Opening a pack without mounting it

`open()` reads only the header and the file list. `get_entries()` returns `path`, `size`, `offset`, `md5`, `encrypted`, `removal`, `delta` and `pending` per file.

**GDScript**
```gdscript
var package := PckPackageServer.open("user://mods/level_pack.pck")
if package:
	print(package.format_version, " ", package.engine_version)
	for entry in package.get_entries():
		print(entry.path, " ", entry.size, " ", entry.md5)
	var text := PckPackageServer.read_file(package, "res://levels/readme.txt").get_string_from_utf8()
	print(PckPackageServer.verify(package) == OK)
```

**C#**
```csharp
PckPackage package = PckPackageServer.Open("user://mods/level_pack.pck");
if (package != null)
{
    GD.Print(package.FormatVersion, " ", package.EngineVersion);
    foreach (Godot.Collections.Dictionary entry in package.GetEntries())
        GD.Print(entry["path"], " ", entry["size"], " ", entry["md5"]);
    string text = PckPackageServer.ReadFile(package, "res://levels/readme.txt").GetStringFromUtf8();
    GD.Print(PckPackageServer.Verify(package) == Error.Ok);
}
```

**C++ (GDExtension)**
```cpp
PckPackageServer *server = PckPackageServer::get_singleton();
Ref<PckPackage> package = server->open("user://mods/level_pack.pck");
if (package.is_valid()) {
	TypedArray<Dictionary> entries = package->get_entries();
	PackedByteArray data = server->read_file(package, "res://levels/readme.txt");
	Error err = server->verify(package);
}
```

`open(path, key, offset)` also reads packs embedded in another file: pass the `offset`, or `0` for a pack appended to the end of a self-contained executable. Format versions 2 to 4 are read, also from packs of a newer engine version.

## Editing and building a pack

Edits stay in memory until `build()` writes a new pack. `PckPackage.new()` is an empty pack.

**GDScript**
```gdscript
var package := PckPackageServer.open("user://mods/level_pack.pck")
package.add_file_from_buffer("res://levels/extra.txt", "Hello".to_utf8_buffer())
package.add_file("res://levels/icon.png", "user://export/icon.png")
package.remove_file("res://levels/old.tscn")
package.rename_file("res://levels/a.tscn", "res://levels/first.tscn")
package.mark_removal("res://levels/from_base_game.tscn") # Removes the file from earlier packs when mounted.
PckPackageServer.build(package, "user://mods/level_pack_v2.pck")
```

**C#**
```csharp
PckPackage package = PckPackageServer.Open("user://mods/level_pack.pck");
package.AddFileFromBuffer("res://levels/extra.txt", "Hello".ToUtf8Buffer());
package.AddFile("res://levels/icon.png", "user://export/icon.png");
package.RemoveFile("res://levels/old.tscn");
package.RenameFile("res://levels/a.tscn", "res://levels/first.tscn");
package.MarkRemoval("res://levels/from_base_game.tscn");
PckPackageServer.Build(package, "user://mods/level_pack_v2.pck");
```

**C++ (GDExtension)**
```cpp
Ref<PckPackage> package = PckPackageServer::get_singleton()->open("user://mods/level_pack.pck");
package->add_file_from_buffer("res://levels/extra.txt", String("Hello").to_utf8_buffer());
package->remove_file("res://levels/old.tscn");
PckPackageServer::get_singleton()->build(package, "user://mods/level_pack_v2.pck");
```

- `build()` writes the current pack format with `alignment` and `encrypted_directory` of the package.
- Building onto the pack the package was read from works: a temporary file is written first, then replaces the pack, and the package is read again.
- Building onto a mounted pack fails with `ERR_BUSY`: unmount it first.
- Packs with delta patches can't be rebuilt (`ERR_UNAVAILABLE`).

## Mounting and unmounting

**GDScript**
```gdscript
PckPackageServer.pack_mounted.connect(func(path): print("mounted ", path))
PckPackageServer.pack_unmounted.connect(func(path): print("unmounted ", path))
if PckPackageServer.mount("user://mods/level_pack_v2.pck") == OK:
	print(PckPackageServer.get_mounted())
	PckPackageServer.unmount("user://mods/level_pack_v2.pck")
```

**C#**
```csharp
PckPackageServer.PackMounted += path => GD.Print("mounted ", path);
PckPackageServer.PackUnmounted += path => GD.Print("unmounted ", path);
if (PckPackageServer.Mount("user://mods/level_pack_v2.pck") == Error.Ok)
{
    GD.Print(string.Join(", ", PckPackageServer.GetMounted()));
    PckPackageServer.Unmount("user://mods/level_pack_v2.pck");
}
```

**C++ (GDExtension)**
```cpp
PckPackageServer *server = PckPackageServer::get_singleton();
if (server->mount("user://mods/level_pack_v2.pck") == OK) {
	PackedStringArray mounted = server->get_mounted();
	server->unmount("user://mods/level_pack_v2.pck");
}
```

- `mount()` returns `ERR_FILE_NOT_FOUND` or `ERR_FILE_UNRECOGNIZED` without printing, so that games can probe for optional packs.
- `unmount()` removes the files of the pack from `res://`. Files it replaced come back from earlier packs, and files it removed come back too: the file list is rebuilt from the remaining packs in mount order.
- `get_mounted()` lists the main pack (also when embedded in the executable, and `res://assets.sparsepck` on Android), packs from `mount()` and from `ProjectSettings.load_resource_pack()`. The main pack can't be unmounted (`is_main_pack()`).
- Resources already loaded from the pack stay valid in memory and in the resource cache; they are not freed.

## Which pack provides a file

**GDScript**
```gdscript
PckPackageServer.mount("user://dlc_1.pck")
PckPackageServer.mount("user://dlc_2.pck") # Also has res://levels/boss.tscn.
print(PckPackageServer.get_pack_of("res://levels/boss.tscn")) # user://dlc_2.pck
```

**C#**
```csharp
GD.Print(PckPackageServer.GetPackOf("res://levels/boss.tscn")); // user://dlc_2.pck
```

**C++ (GDExtension)**
```cpp
String pack = PckPackageServer::get_singleton()->get_pack_of("res://levels/boss.tscn");
```

An empty string means the file does not come from a pack: project files in the editor, or files inside an Android APK.

## Encrypted packs

A key is 64 hexadecimal characters (256 bits), as for `PCKPacker`. An empty key means the key compiled into the engine.

**GDScript**
```gdscript
var package := PckPackageServer.open("user://secret.pck", my_key)
if package == null:
	push_error("Wrong key or not a pack.")
```

**C#**
```csharp
PckPackage package = PckPackageServer.Open("user://secret.pck", myKey);
```

**C++ (GDExtension)**
```cpp
Ref<PckPackage> package = PckPackageServer::get_singleton()->open("user://secret.pck", my_key);
```

With a wrong key, `open()` returns `null` for an encrypted file list, and `read_file()` returns an empty array for an encrypted file; both print "wrong key or corrupt data". `build(package, path, key)` encrypts the encrypted entries again with `key`.

## Limitations

| Platform | Open / read / verify | Build | Mount / unmount |
|---|---|---|---|
| Windows, Linux, macOS | ✔ | ✔ any writable path | ✔ |
| Android, iOS | ✔ | ✔ `user://` only | ✔; APK files outside packs: `get_pack_of()` = "" |
| Web | ✔ packs in the main PCK or `user://` | ✔ `user://` only (IndexedDB, persisted asynchronously) | ✔ |

- `unmount()` must be called on the main thread, and not while a threaded load reads from the pack. Its cost grows with the number of files in the remaining packs (only file lists are read, no data).
- `mount()` uses the key compiled into the engine for encrypted packs.
- `read_file()` and `build()` hold one file at a time in memory.
- Sparse bundles (`res://assets.sparsepck`) open and list, but their files can't be read or verified through `PckPackageServer`.
