# PCK packages

`PckPackageServer` is the one place for `.pck` files. It opens a pack and lists its files without mounting it, reads and verifies single files, edits the file list in memory (`PckPackage`), builds a new pack, mounts and unmounts packs, and tells which pack provides a `res://` file. Mods, DLC, patches and level editors need exactly this. `ProjectSettings.load_resource_pack()` still works and now calls `PckPackageServer.mount()`; `build()` uses `PCKPacker`.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Editing and building](#editing-and-building)<br>
3\. [Mounting](#mounting)<br>
4\. [Encrypted packs](#encrypted-packs)<br>
5\. [Platforms](#platforms)<br>
6\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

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

if PckPackageServer.mount("user://mods/level_pack.pck") == OK:
	print(PckPackageServer.get_mounted())
	PckPackageServer.unmount("user://mods/level_pack.pck")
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

if (PckPackageServer.Mount("user://mods/level_pack.pck") == Error.Ok)
{
    GD.Print(string.Join(", ", PckPackageServer.GetMounted()));
    PckPackageServer.Unmount("user://mods/level_pack.pck");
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

if (server->mount("user://mods/level_pack.pck") == OK) {
	PackedStringArray mounted = server->get_mounted();
	server->unmount("user://mods/level_pack.pck");
}
```

`open(path, key, offset)` also reads packs embedded in another file: pass the `offset`, or `0` for a pack appended to a self-contained executable. Format versions 2 to 4 are read, also from newer engines.

## Editing and building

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

- `build()` writes the current pack format with the `alignment` and `encrypted_directory` of the package. Building onto the pack it was read from works (temporary file, then replace, then re-read). Building onto a mounted pack fails with `ERR_BUSY`; packs with delta patches can't be rebuilt (`ERR_UNAVAILABLE`).

## Mounting

Signals: `pack_mounted(path)`, `pack_unmounted(path)` (`PckPackageServer.pack_mounted.connect(...)`; C#: `PckPackageServer.PackMounted += ...`).

- `mount()` returns `ERR_FILE_NOT_FOUND` or `ERR_FILE_UNRECOGNIZED` without printing, so games can probe for optional packs.
- `unmount()` removes the pack's files from `res://`; files it replaced or removed come back, because the file list is rebuilt from the remaining packs in mount order.
- `get_mounted()` lists the main pack (also when embedded, and `res://assets.sparsepck` on Android), packs from `mount()` and from `load_resource_pack()`. The main pack can't be unmounted (`is_main_pack()`).
- Resources already loaded from the pack stay valid; they are not freed.

`get_pack_of(path)` tells which pack provides a file (the last mounted wins). An empty string means no pack: project files in the editor, or files inside an Android APK.

```gdscript
PckPackageServer.mount("user://dlc_1.pck")
PckPackageServer.mount("user://dlc_2.pck") # Also has res://levels/boss.tscn.
print(PckPackageServer.get_pack_of("res://levels/boss.tscn")) # user://dlc_2.pck
```
```csharp
GD.Print(PckPackageServer.GetPackOf("res://levels/boss.tscn")); // user://dlc_2.pck
```
```cpp
String pack = PckPackageServer::get_singleton()->get_pack_of("res://levels/boss.tscn");
```

## Encrypted packs

A key is 64 hexadecimal characters (256 bits), as for `PCKPacker`; an empty key means the key compiled into the engine. With a wrong key, `open()` returns `null` for an encrypted file list and `read_file()` returns an empty array for an encrypted file; both print "wrong key or corrupt data". `build(package, path, key)` encrypts the encrypted entries again with `key`.

```gdscript
var package := PckPackageServer.open("user://secret.pck", my_key)
if package == null:
	push_error("Wrong key or not a pack.")
```
```csharp
PckPackage package = PckPackageServer.Open("user://secret.pck", myKey);
```
```cpp
Ref<PckPackage> package = PckPackageServer::get_singleton()->open("user://secret.pck", my_key);
```

## Platforms

| Platform | Open / read / verify | Build | Mount / unmount |
|---|---|---|---|
| Windows, Linux, macOS | ✔ | ✔ any writable path | ✔ |
| Android, iOS | ✔ | ✔ `user://` only | ✔; APK files outside packs: `get_pack_of()` = "" |
| Web | ✔ packs in the main PCK or `user://` | ✔ `user://` only (IndexedDB, persisted asynchronously) | ✔ |

## Limitations

- `unmount()` must be called on the main thread, and not while a threaded load reads from the pack. Its cost grows with the files in the remaining packs (only file lists are read).
- `mount()` uses the compiled-in key for encrypted packs.
- `read_file()` and `build()` hold one file at a time in memory.
- Sparse bundles (`res://assets.sparsepck`) open and list, but their files can't be read or verified.
- No pack metadata, versions or dependencies; no editor UI.

Classes: [PckPackageServer](Class-PckPackageServer), [PckPackage](Class-PckPackage). Path prefixes: [Path-Prefixes](Path-Prefixes).
Issue: #10
