# Scene formats

`ResourceLoader` loads `.gltf`, `.glb` and `.fbx` files as a `PackedScene` at runtime, without the editor's import step: from `user://`, from absolute paths, from path prefixes such as `mods://`, and from `res://` files that are not imported ("Keep File"). `ResourceSaver` saves a `PackedScene` as `.gltf` or `.glb`. Use it for mods, user content, downloaded models and level editors in a game. Files that the editor imports keep loading as imported scenes, exactly as before.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
&emsp;2.1\. [Which files load this way](#which-files-load-this-way)<br>
&emsp;2.2\. [Project settings](#project-settings)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

Save a scene as `.glb`, load it again (also on a thread) and add it to the tree.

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

ResourceSaver.save(scene, "user://models/ship.glb")

var loaded := load("user://models/ship.glb") as PackedScene
add_child(loaded.instantiate())

# Large files: load on a thread.
ResourceLoader.load_threaded_request("user://models/ship.glb")
# ... later:
var threaded := ResourceLoader.load_threaded_get("user://models/ship.glb") as PackedScene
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

ResourceSaver.Save(scene, "user://models/ship.glb");

var loaded = ResourceLoader.Load<PackedScene>("user://models/ship.glb");
AddChild(loaded.Instantiate());

ResourceLoader.LoadThreadedRequest("user://models/ship.glb");
// ... later:
var threaded = ResourceLoader.LoadThreadedGet("user://models/ship.glb") as PackedScene;
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/packed_scene.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/classes/resource_saver.hpp>

using namespace godot;

void ModelSpawner::save_and_spawn(const Ref<PackedScene> &p_scene) {
	ResourceSaver::get_singleton()->save(p_scene, "user://models/ship.glb");
	Ref<PackedScene> loaded = ResourceLoader::get_singleton()->load("user://models/ship.glb");
	if (loaded.is_valid()) {
		add_child(loaded->instantiate());
	}
}
```

An `.fbx` file loads the same way (`load("user://models/tree.fbx")`); FBX cannot be saved.

For full control (extensions, image formats, root node mode, buffers instead of files) use `GLTFDocument`/`FBXDocument` and `GLTFState` directly; this feature uses them with the settings below.

## Reference

| Call | `.gltf` | `.glb` | `.fbx` |
|---|---|---|---|
| `ResourceLoader.load()`, `load()` | yes | yes | yes |
| `ResourceLoader.load_threaded_request()` | yes | yes | yes |
| `ResourceLoader.exists()`, `get_resource_type()` (`"PackedScene"`) | yes | yes | yes |
| `ResourceSaver.save(packed_scene, path)` | yes: JSON + external buffer `<name>0.bin` + image files | yes: one binary file | no (`ERR_FILE_UNRECOGNIZED`) |

- **Result:** a `PackedScene` built with `GLTFDocument.generate_scene()` and `PackedScene.pack()`. Meshes are `MeshInstance3D` nodes, also in `@tool` scripts in the editor. Animations are in an `AnimationPlayer`.
- **Cache:** the resource is cached under its path like every resource; use `ResourceLoader.CACHE_MODE_IGNORE` or `CACHE_MODE_REPLACE` after the file changed.
- **Saving:** the scene is instantiated, written with the `GLTFDocument` defaults (PNG images, single root node) and freed again.

### Which files load this way

| File | Loaded by |
|---|---|
| `user://…`, absolute path, path prefix (for example `mods://`) | this loader |
| `res://…` without an `.import` file | this loader |
| `res://…` with import mode "Keep File" (exported as is) | this loader |
| `res://…` imported as a scene (normal case) | the imported scene, as before |

In the editor's file dialogs the formats appear only once, through the importer; "Save Scene As" keeps offering `.tscn`/`.scn` (use **Scene > Export As > glTF 2.0 Scene** there).

### Project settings

Read on every load, no restart. Shared by glTF and FBX.

| Setting | Type | Default | Meaning |
|---|---|---|---|
| `filesystem/scene_formats/embedded_image_handling` | enum | Embed as Uncompressed | Discard All Textures, Extract Textures (editor only, at runtime like Embed as Uncompressed), Embed as Basis Universal, Embed as Uncompressed. |
| `filesystem/scene_formats/import_animations` | bool | `true` | Create the `AnimationPlayer` with the animations. |
| `filesystem/scene_formats/animation_fps` | float | `30` | Bake frame rate of animations. |
| `filesystem/scene_formats/animation_trimming` | bool | `false` | Trim unchanged starts and ends of animations. |
| `filesystem/scene_formats/remove_immutable_tracks` | bool | `true` | Remove tracks whose value never changes. |

## Platforms

| Platform | Load glTF/GLB | Save glTF/GLB | Load FBX |
|---|---|---|---|
| Windows, Linux, macOS | yes | yes | yes |
| Android, iOS | yes | yes (`user://`) | yes |
| Web | yes (`user://` in IndexedDB, PCK) | yes (`user://`) | yes |

On the Web (single-threaded default export) `load_threaded_request()` runs without worker threads, as for every resource. A large file needs memory for the parsed data plus the generated scene.

## Limitations

- FBX is read only (the ufbx library cannot write).
- No per-file import options: the project settings apply to every file. For other options use `GLTFDocument`/`GLTFState` directly.
- `res://` files that the editor imports are not read raw; they load as the imported scene.
- Saving writes what `GLTFDocument.append_from_scene()` supports (meshes, materials, skeletons, animations, cameras, lights); other nodes are written as empty nodes.

Classes: [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver).
Issue: #95
