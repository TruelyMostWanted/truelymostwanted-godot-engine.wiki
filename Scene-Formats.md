# Scene formats

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#95](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/95) [!120](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/120)

Load 3D models that a player or a mod brings along, and export scenes from an in-game level editor. `load()` reads `.gltf`, `.glb` and `.fbx` files at runtime as a `PackedScene`, and `ResourceSaver.save()` writes a `PackedScene` as `.gltf` or `.glb`.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Change how models are imported at runtime](#change-how-models-are-imported-at-runtime)<br>
3\. [Spawn a model from the mods folder](#spawn-a-model-from-the-mods-folder)<br>
4\. [Export a scene as GLB](#export-a-scene-as-glb)<br>
5\. [Load a large model in the background](#load-a-large-model-in-the-background)<br>
6\. [Further](#further)<br>
&emsp;6.1\. [Platforms](#platforms)<br>
&emsp;6.2\. [Limitations](#limitations)<br>
&emsp;6.3\. [Related](#related)
<!-- /toc -->

## How it works

The runtime loader reads the file with `GLTFDocument` (or `FBXDocument`), builds the scene with `generate_scene()` and packs it into a `PackedScene`. Meshes become `MeshInstance3D` nodes and animations an `AnimationPlayer`. The saver instantiates the scene, writes it with the `GLTFDocument` defaults and frees it again: `.glb` is one binary file, `.gltf` is JSON plus a `<name>0.bin` buffer and image files next to it. Files that the editor imports keep loading as imported scenes ([which files load raw](Loader-Index#load-runtime-files-next-to-imported-ones)). For full control (extensions, buffers instead of files), use `GLTFDocument` and `GLTFState` directly.

Full API: [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver).

## Change how models are imported at runtime

The project settings under **Filesystem > Scene Formats** (with **Advanced Settings** on) apply to every runtime load of glTF and FBX; they are read on each load. For example, to drop all textures of user models and skip animations, set `filesystem/scene_formats/embedded_image_handling` to **Discard All Textures** and `filesystem/scene_formats/import_animations` to `false`.

![Project Settings, section Filesystem > Scene Formats](images/Scene-Formats/ps-filesystem-scene-formats.png)

They can also be changed from code:

**GDScript**
```gdscript
ProjectSettings.set_setting("filesystem/scene_formats/import_animations", false)
```

**C#**
```csharp
ProjectSettings.SetSetting("filesystem/scene_formats/import_animations", false);
```

**C++ (GDExtension)**
```cpp
ProjectSettings::get_singleton()->set_setting("filesystem/scene_formats/import_animations", false);
```

The other settings are `animation_fps` (bake rate, 30), `animation_trimming` and `remove_immutable_tracks`.

## Spawn a model from the mods folder

**GDScript**
```gdscript
var scene := load("user://mods/ships/cutter.glb") as PackedScene
add_child(scene.instantiate())
```

**C#**
```csharp
var scene = GD.Load<PackedScene>("user://mods/ships/cutter.glb");
AddChild(scene.Instantiate());
```

**C++ (GDExtension)**
```cpp
Ref<PackedScene> scene = ResourceLoader::get_singleton()->load("user://mods/ships/cutter.glb");
if (scene.is_valid()) {
	add_child(scene->instantiate());
}
```

`.gltf` and `.fbx` files load the same way. A model is cached under its path; after the file changed, load it with `ResourceLoader.CACHE_MODE_REPLACE`.

## Export a scene as GLB

Pack the nodes into a `PackedScene` (every node needs the root as `owner`) and save it.

**GDScript**
```gdscript
var ship := Node3D.new()
var hull := MeshInstance3D.new()
hull.mesh = BoxMesh.new()
ship.add_child(hull)
hull.owner = ship

var scene := PackedScene.new()
scene.pack(ship)
ship.free()
ResourceSaver.save(scene, "user://exports/ship.glb")
```

**C#**
```csharp
var ship = new Node3D();
var hull = new MeshInstance3D { Mesh = new BoxMesh() };
ship.AddChild(hull);
hull.Owner = ship;

var scene = new PackedScene();
scene.Pack(ship);
ship.Free();
ResourceSaver.Save(scene, "user://exports/ship.glb");
```

**C++ (GDExtension)**
```cpp
Node3D *ship = memnew(Node3D);
MeshInstance3D *hull = memnew(MeshInstance3D);
hull->set_mesh(memnew(BoxMesh));
ship->add_child(hull);
hull->set_owner(ship);

Ref<PackedScene> scene;
scene.instantiate();
scene->pack(ship);
memdelete(ship);
ResourceSaver::get_singleton()->save(scene, "user://exports/ship.glb");
```

Save as `user://exports/ship.gltf` to get a text file other tools can diff. FBX can't be saved.

## Load a large model in the background

**GDScript**
```gdscript
ResourceLoader.load_threaded_request("user://mods/ships/carrier.glb")
# Later, when load_threaded_get_status() returns THREAD_LOAD_LOADED:
var scene := ResourceLoader.load_threaded_get("user://mods/ships/carrier.glb") as PackedScene
add_child(scene.instantiate())
```

**C#**
```csharp
ResourceLoader.LoadThreadedRequest("user://mods/ships/carrier.glb");
// Later, when LoadThreadedGetStatus() returns Loaded:
var scene = (PackedScene)ResourceLoader.LoadThreadedGet("user://mods/ships/carrier.glb");
AddChild(scene.Instantiate());
```

**C++ (GDExtension)**
```cpp
ResourceLoader::get_singleton()->load_threaded_request("user://mods/ships/carrier.glb");
// Later, when load_threaded_get_status() returns THREAD_LOAD_LOADED:
Ref<PackedScene> scene = ResourceLoader::get_singleton()->load_threaded_get("user://mods/ships/carrier.glb");
add_child(scene->instantiate());
```

## Further

### Platforms

All platforms load and save glTF/GLB and load FBX. On the Web, files come from `user://` (IndexedDB) and the PCK, and background loads run on the main thread. A large model needs memory for the parsed file and the generated scene at the same time.

### Limitations

- FBX is read-only.
- No per-file import options; the project settings apply to all files.
- Saving writes what `GLTFDocument.append_from_scene()` supports (meshes, materials, skeletons, animations, cameras, lights); other nodes become empty nodes.
- In the editor, "Save Scene As" still offers `.tscn` and `.scn`; use **Scene > Export As > glTF 2.0 Scene** there.

### Related

- [Image Files](Image-Files), [Loader Index](Loader-Index), [Load Results](Load-Results).

Issue: #95
