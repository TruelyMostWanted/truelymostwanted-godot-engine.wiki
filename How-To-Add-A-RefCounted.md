# How to add a RefCounted

A **RefCounted** is an object that frees itself when the last reference is gone. Use it for things that live while someone holds them: the state of one run, a typed result, a running request. This page copies `FlowGraphPlayback`, `FilesManifestValidation` and `LoadRequest`. First check the kind: [How to choose a class kind](How-To-Nodes-And-Resources).

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [When yes, when no](#when-yes-when-no)<br>
&emsp;2.1\. [RefCounted or Object?](#refcounted-or-object)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Step 1: Write the class](#step-1-write-the-class)<br>
5\. [Step 2: Decide who creates it](#step-2-decide-who-creates-it)<br>
6\. [Step 3: Bind the API](#step-3-bind-the-api)<br>
7\. [Step 4: Register it](#step-4-register-it)<br>
8\. [Data model under the hood](#data-model-under-the-hood)<br>
9\. [Watch out](#watch-out)<br>
10\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
11\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Check that it is runtime state, a result or a handle (list below).
2. `GDCLASS(MyClass, RefCounted)`; hold it as `Ref<MyClass>`, create it with `instantiate()`.
3. Decide who creates it: a node, a server or a factory method of a Resource.
4. Bind the API; read-only results get properties without a setter.
5. Keep hot-path data in plain C++ structs inside.
6. Do the [common steps](How-To-Nodes-And-Resources#common-steps-for-every-kind): register, docs, test, build.

## When yes, when no
Use a RefCounted for …
- **playback state**: the state of one run of a Resource (`FlowGraphPlayback`, Godot's `AudioStreamPlayback`). Two players can run the same Resource at once.
- **typed results**: several return values of one call, instead of a `Dictionary` (`FilesManifestValidation`, `HTTPResponse`, `FlowExit`).
- **handles and requests**: something running that the caller watches or cancels (`LoadRequest`, Godot's `Tween`, `SceneTreeTimer`).
- helper objects that scripts pass around but never save.

Don't use a RefCounted for …
- data that is edited or saved → [Resource](How-To-Add-A-Resource). **Options too**: the fork makes them a Resource with typed properties (`SerializerOptions`), even where Godot uses a RefCounted (`PhysicsRayQueryParameters3D`).
- something in the scene tree → [Node](How-To-Add-A-Node).
- one shared state for the game → [server](How-To-Add-A-Server).
- thousands of tiny entries per frame → plain structs ([below](#data-model-under-the-hood)) or RIDs in a server.

### RefCounted or Object?
- A plain `Object` is never freed by itself: someone must call `memdelete()` (C++) or `free()` (script). Forget it and it leaks.
- So plain `Object` only for singletons (servers, created and deleted in `register_*_types`) and for Nodes (the tree frees them).
- Everything else that is created at runtime: `RefCounted`.

## Where the files go
- Next to the class that creates it: playbacks beside their Resource, results beside their server.
- Small helper classes may share the header of their owner (`FlowExit` is in `flow_graph_playback.h`).

| Example | Where |
|---|---|
| Playback | [`modules/flow_graph/flow_graph_playback.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/modules/flow_graph/flow_graph_playback.h) |
| Typed result | [`core/io/files_manifest_validation.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/core/io/files_manifest_validation.h) |
| Handle / request | [`scene/main/load_request.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/main/load_request.h) |

## Step 1: Write the class
- `GDCLASS(MyClass, RefCounted)`. A result is read-only: no public setters, the creator is a `friend`.

<!-- embed: core/io/files_manifest_validation.h#L37-L56 -->
```cpp
class FilesManifestValidation : public RefCounted {
    GDCLASS(FilesManifestValidation, RefCounted);

    friend class FilesManifestServer;

    Error error = ERR_UNCONFIGURED;
    PackedStringArray missing_folders;
    PackedStringArray missing_files;
    PackedStringArray unknown_extensions;

protected:
    static void _bind_methods();

public:
    bool is_valid() const { return error == OK; }
    Error get_error() const { return error; }
    PackedStringArray get_missing_folders() const { return missing_folders; }
    PackedStringArray get_missing_files() const { return missing_files; }
    PackedStringArray get_unknown_extensions() const { return unknown_extensions; }
};
```
<sub>[`core/io/files_manifest_validation.h`, lines 37–56](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/io/files_manifest_validation.h#L37-L56)</sub>
<!-- /embed -->

## Step 2: Decide who creates it
- Hold it as `Ref<MyClass>` and create it with `instantiate()`. Never `memnew` into a raw pointer and forget it.
- A **server** returns a fresh result per call:

<!-- embed: core/io/files_manifest_server.cpp#L243-L251 -->
```cpp
Ref<FilesManifestValidation> FilesManifestServer::validate(const String &p_name) {
    Ref<FilesManifestValidation> result;
    result.instantiate();
    Entry *entry = _get_entry(p_name);
    if (entry == nullptr) {
        // `_get_entry()` already printed the error.
        result->error = ERR_DOES_NOT_EXIST;
        return result;
    }
```
<sub>[`core/io/files_manifest_server.cpp`, lines 243–251](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/io/files_manifest_server.cpp#L243-L251)</sub>
<!-- /embed -->

- A **Node** owns a playback for its whole life ([How to add a Node](How-To-Add-A-Node#step-1-write-the-header)):

<!-- embed: modules/flow_graph/flow_graph_player.h#L56 -->
```cpp
Ref<FlowGraphPlayback> playback;
```
<sub>[`modules/flow_graph/flow_graph_player.h`, line 56](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/modules/flow_graph/flow_graph_player.h#L56)</sub>
<!-- /embed -->

- A **Resource** can have a factory method that hands out one playback per use. Godot's model:

<!-- embed: scene/resources/audio/audio_stream.h#L205 -->
```cpp
virtual Ref<AudioStreamPlayback> instantiate_playback();
```
<sub>[`scene/resources/audio/audio_stream.h`, line 205](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/resources/audio/audio_stream.h#L205)</sub>
<!-- /embed -->

## Step 3: Bind the API
- Bind methods as usual ([common steps](How-To-Nodes-And-Resources#bind-methods-properties-and-enums)).
- Read-only properties have an empty setter, so scripts can write `result.valid` but not assign it:

<!-- embed: core/io/files_manifest_validation.cpp#L42-L46 -->
```cpp
ADD_PROPERTY(PropertyInfo(Variant::BOOL, "valid"), "", "is_valid");
ADD_PROPERTY(PropertyInfo(Variant::INT, "error"), "", "get_error");
ADD_PROPERTY(PropertyInfo(Variant::PACKED_STRING_ARRAY, "missing_folders"), "", "get_missing_folders");
ADD_PROPERTY(PropertyInfo(Variant::PACKED_STRING_ARRAY, "missing_files"), "", "get_missing_files");
ADD_PROPERTY(PropertyInfo(Variant::PACKED_STRING_ARRAY, "unknown_extensions"), "", "get_unknown_extensions");
```
<sub>[`core/io/files_manifest_validation.cpp`, lines 42–46](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/io/files_manifest_validation.cpp#L42-L46)</sub>
<!-- /embed -->

## Step 4: Register it
- `GDREGISTER_CLASS` when a script may create one with `new()` (`FlowGraphPlayback`, `LoadRequest`, results for tests).
- `GDREGISTER_ABSTRACT_CLASS` when an instance from `new()` would not work, and only the engine hands it out:

<!-- embed: scene/register_scene_types.cpp#L1227 -->
```cpp
GDREGISTER_ABSTRACT_CLASS(SceneTreeTimer); // sorry, you can't create it
```
<sub>[`scene/register_scene_types.cpp`, line 1227](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/register_scene_types.cpp#L1227)</sub>
<!-- /embed -->

## Data model under the hood
- The API is objects; the inside is plain C++ structs in `LocalVector`, `Vector` or `HashMap`. They are not bound, not `Variant`, not `Dictionary`.
- Code that runs every frame reads these arrays directly. `Variant` and `Dictionary` belong at the API boundary ([`truely/ARCHITECTURE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/ARCHITECTURE.md), 4.1 and 4.2).
- `FlowGraphPlayback` keeps its subgraph stack as structs:

<!-- embed: modules/flow_graph/flow_graph_playback.h#L128-L141 -->
```cpp
struct Frame {
    Ref<FlowGraph> graph;
    int node_id = -1;
    Dictionary memory; // node id -> Variant, touched nodes only.
};
struct Evaluation {
    Ref<FlowGraph> graph;
    int node_id = -1;
};

Ref<FlowGraph> graph;
Ref<FlowBlackboard> blackboard;
LocalVector<Frame> stack;
LocalVector<Evaluation> evaluations;
```
<sub>[`modules/flow_graph/flow_graph_playback.h`, lines 128–141](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/modules/flow_graph/flow_graph_playback.h#L128-L141)</sub>
<!-- /embed -->

- A script that needs one entry gets a copy or a typed result (`get_available_exits()` returns `FlowExit` objects), not the struct.

## Watch out
- *Memory never freed* → a reference cycle: A holds `Ref<B>`, B holds `Ref<A>`. One side must hold less.
  - The owner holds `Ref`, the child a plain pointer that the owner clears (`LoadRequest`):

<!-- embed: scene/main/load_request.h#L113-L114 -->
```cpp
LoadRequest *parent = nullptr;
LocalVector<Ref<LoadRequest>> steps;
```
<sub>[`scene/main/load_request.h`, lines 113–114](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/main/load_request.h#L113-L114)</sub>
<!-- /embed -->

  - Or an `ObjectID`, resolved with `ObjectDB::get_instance()` when needed (`FlowGraphPlayer::media_node`). In scripts: `weakref()`.
- *Object freed while in use* → stored a raw pointer to a RefCounted without a `Ref`.
- *Crash or leak in a script* → class derives from `Object`, not `RefCounted`.
- *Results as `Dictionary`* → not allowed; keys are not typed or documented ([`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md), 1.2a). Exception: the same shape as an existing Godot method.
- Signals of a RefCounted emitted from a thread: defer them to the main thread (Web builds may have no threads).

## From GDScript, C# or GDExtension?
- **GDScript:** a script without `extends` is already a RefCounted. `class_name MyResult extends RefCounted`.
- **C#:** `public partial class MyResult : RefCounted`; `[GlobalClass]` only if the editor must list it.
- **GDExtension:** same C++ as above; `Ref<T>` and `instantiate()` exist in `godot_cpp` too.

## Checklist
- [ ] It is run state, a typed result or a handle. Not saved, not in the tree, not global.
- [ ] Options are a Resource, not a RefCounted or `Dictionary`.
- [ ] Held as `Ref<>`, created with `instantiate()`; a clear creator (node, server, factory).
- [ ] Results read-only (getters, empty-setter properties).
- [ ] No `Ref` cycles: back links as plain pointer or `ObjectID`.
- [ ] Hot-path data in plain structs, not bound.
- [ ] Registered with `GDREGISTER_CLASS` or `GDREGISTER_ABSTRACT_CLASS`.
- [ ] [Common steps](How-To-Nodes-And-Resources#common-steps-for-every-kind) done: docs, test, glue.

See also: [How to add a Resource](How-To-Add-A-Resource), [How to add a Node](How-To-Add-A-Node), [How to add a server](How-To-Add-A-Server).
