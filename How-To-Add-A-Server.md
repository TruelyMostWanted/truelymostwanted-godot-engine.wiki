# How to add a Server (singleton)

A **server** is one object for the whole game that owns shared state: `AudioServer`, `RenderingServer`, and here `PathPrefixServer`, `TimerServer` or the settings servers. You call it from anywhere (`TimerServer.timer_create()`), with no node in the scene. Models to copy: [`TimerServer`](Class-TimerServer) (#379) and [`PathPrefixServer`](Class-PathPrefixServer).

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Server, Resource or Node?](#server-resource-or-node)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Naming](#naming)<br>
5\. [Step 1: Write the class](#step-1-write-the-class)<br>
6\. [Step 2: Bind the API](#step-2-bind-the-api)<br>
7\. [Step 3: Create, register, delete](#step-3-create-register-delete)<br>
8\. [Step 4: Many things? Use RIDs](#step-4-many-things-use-rids)<br>
9\. [Step 5: Per-frame work](#step-5-per-frame-work)<br>
10\. [Step 6: Threads and the Web](#step-6-threads-and-the-web)<br>
11\. [Watch out](#watch-out)<br>
12\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
13\. [Checklist](#checklist)
<!-- /toc -->

## At a glance

1. Pick the layer: `core`, `servers`, `scene` or a module.
2. Write the class: `static singleton`, `get_singleton()`, set in the constructor.
3. Bind methods, signals and enums in `_bind_methods()`.
4. In the `register_*_types.cpp`: register the class, `memnew` it, `add_singleton()`; `memdelete` it on shutdown.
5. Many things? Hand out `RID`s from an `RID_Owner`.
6. Per-frame work? Let the main loop call the server.
7. Decide threads and Web; add docs, tests, glossary entry.

## Server, Resource or Node?

| You need ... | Use |
|---|---|
| state the whole game shares (devices, settings, a pool of timers) | **Server** |
| data you edit in the Inspector and save | Resource, see [How to add a new Node or Resource](How-To-Nodes-And-Resources) |
| something placed in a scene | Node (it may use a server inside, like `Timer` uses `TimerServer`) |

- The server is the **only way** to its state. Nodes and resources ask it; they keep no copy.
- GDScript sees a global, C# a static class (plus `TimerServerInstance` for signals), GDExtension uses `Engine.get_singleton("TimerServer")`.

## Where the files go

Code may only depend **downwards**: `core` <- `servers` <- `scene` <- `editor`. Pick the lowest layer that works.

| Folder | When | Registered in | Example |
|---|---|---|---|
| [`core/io/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/core/io) | only core types | [`core/register_core_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/core/register_core_types.cpp) | `path_prefix_server.*` |
| [`servers/<area>/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/servers) | low-level, no scene types | [`servers/register_server_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/servers/register_server_types.cpp) | `settings/audio_bus_settings_server.*` |
| [`scene/main/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/scene/main), [`scene/audio/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/scene/audio) | needs nodes, resources or `SceneTree` | [`scene/register_scene_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/register_scene_types.cpp) | `timer_server.*`, `audio_mixer_server.*` |
| [`modules/<name>/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules) | part of an optional module | the module `register_types.cpp` | [How to add a module](How-To-Add-A-Module) |

`AudioMixerServer` is in `scene/audio/` because it needs `AudioStream`, a scene type. When unsure, look at your `#include`s.

## Naming

- Class `<Thing>Server`, files `<thing>_server.h` / `.cpp`. Acronyms stay capital (`TTSServer`); C# makes `TtsServer`.
- Methods on one handle start with the thing: `timer_create()`, `timer_start(rid)`. Freeing is `free_rid(rid)`.
- Pairs are symmetric: `register_*` / `unregister_*`, `add_*` / `remove_*`.
- User-edited data (options, layouts) is a `Resource` next to it (`TimerInfo`), not a `Dictionary`.

## Step 1: Write the class

- Inherit `Object`, keep a `static` pointer, expose `get_singleton()`.

<!-- embed: scene/main/timer_server.h#L47-L48 -->
```cpp
class TimerServer : public Object {
    GDCLASS(TimerServer, Object);
```
<sub>[`scene/main/timer_server.h`, lines 47–48](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/main/timer_server.h#L47-L48)</sub>
<!-- /embed -->

<!-- embed: scene/main/timer_server.h#L62 -->
```cpp
static TimerServer *singleton;
```
<sub>[`scene/main/timer_server.h`, line 62](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/main/timer_server.h#L62)</sub>
<!-- /embed -->

<!-- embed: scene/main/timer_server.h#L145 -->
```cpp
static TimerServer *get_singleton();
```
<sub>[`scene/main/timer_server.h`, line 145](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/main/timer_server.h#L145)</sub>
<!-- /embed -->

- The `.cpp` defines the pointer, returns it, and sets it in the constructor. The destructor frees what is left and sets `singleton = nullptr`.

<!-- embed: scene/main/timer_server.cpp#L42-L46 -->
```cpp
TimerServer *TimerServer::singleton = nullptr;

TimerServer *TimerServer::get_singleton() {
    return singleton;
}
```
<sub>[`scene/main/timer_server.cpp`, lines 42–46](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/main/timer_server.cpp#L42-L46)</sub>
<!-- /embed -->

<!-- embed: scene/main/timer_server.cpp#L762-L763 -->
```cpp
TimerServer::TimerServer() {
    singleton = this;
```
<sub>[`scene/main/timer_server.cpp`, lines 762–763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/main/timer_server.cpp#L762-L763)</sub>
<!-- /embed -->

## Step 2: Bind the API

- Every public method, signal and enum goes into `_bind_methods()`.

<!-- embed: scene/main/timer_server.cpp#L692-L694 -->
```cpp
void TimerServer::_bind_methods() {
    ClassDB::bind_method(D_METHOD("timer_create"), &TimerServer::timer_create);
    ClassDB::bind_method(D_METHOD("free_rid", "timer"), &TimerServer::free_rid);
```
<sub>[`scene/main/timer_server.cpp`, lines 692–694](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/main/timer_server.cpp#L692-L694)</sub>
<!-- /embed -->

<!-- embed: scene/main/timer_server.cpp#L735-L736 -->
```cpp
ADD_SIGNAL(MethodInfo("timer_registered", PropertyInfo(Variant::RID, "timer")));
ADD_SIGNAL(MethodInfo("timer_unregistered", PropertyInfo(Variant::RID, "timer")));
```
<sub>[`scene/main/timer_server.cpp`, lines 735–736](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/main/timer_server.cpp#L735-L736)</sub>
<!-- /embed -->

## Step 3: Create, register, delete

Three places in the `register_*_types.cpp` of your layer, here [`scene/register_scene_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/register_scene_types.cpp) for `TimerServer`.

- A static pointer at the top:

<!-- embed: scene/register_scene_types.cpp#L415 -->
```cpp
static TimerServer *timer_server = nullptr;
```
<sub>[`scene/register_scene_types.cpp`, line 415](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/register_scene_types.cpp#L415)</sub>
<!-- /embed -->

- Register the class, create the instance, name it:

<!-- embed: scene/register_scene_types.cpp#L1610-L1612 -->
```cpp
GDREGISTER_ABSTRACT_CLASS(TimerServer);
timer_server = memnew(TimerServer);
Engine::get_singleton()->add_singleton(Engine::Singleton("TimerServer", TimerServer::get_singleton()));
```
<sub>[`scene/register_scene_types.cpp`, lines 1610–1612](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/register_scene_types.cpp#L1610-L1612)</sub>
<!-- /embed -->

- Delete it on shutdown:

<!-- embed: scene/register_scene_types.cpp#L1487-L1490 -->
```cpp
if (timer_server) {
    memdelete(timer_server);
    timer_server = nullptr;
}
```
<sub>[`scene/register_scene_types.cpp`, lines 1487–1490](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/register_scene_types.cpp#L1487-L1490)</sub>
<!-- /embed -->

- `GDREGISTER_ABSTRACT_CLASS` stops scripts from calling `new()` on it. Safer than `GDREGISTER_CLASS`.
- **Order matters:** create before anything that uses it, delete after everything that uses it.
- `PathPrefixServer` does the same in [`core/register_core_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/core/register_core_types.cpp):

<!-- embed: core/register_core_types.cpp#L501 -->
```cpp
_path_prefix_server = memnew(PathPrefixServer);
```
<sub>[`core/register_core_types.cpp`, line 501](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/core/register_core_types.cpp#L501)</sub>
<!-- /embed -->

<!-- embed: core/register_core_types.cpp#L572 -->
```cpp
Engine::get_singleton()->add_singleton(Engine::Singleton("PathPrefixServer", PathPrefixServer::get_singleton(), "PathPrefixServer"));
```
<sub>[`core/register_core_types.cpp`, line 572](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/core/register_core_types.cpp#L572)</sub>
<!-- /embed -->

## Step 4: Many things? Use RIDs

- Store the things in an `RID_Owner`, give out `RID`s. This is how `RenderingServer` stays fast.

<!-- embed: scene/main/timer_server.h#L123 -->
```cpp
mutable RID_Owner<TimerData> timer_owner;
```
<sub>[`scene/main/timer_server.h`, line 123](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/main/timer_server.h#L123)</sub>
<!-- /embed -->

- Creating and freeing:

<!-- embed: scene/main/timer_server.cpp#L278-L299 -->
```cpp
RID TimerServer::timer_create() {
    ERR_FAIL_COND_V_MSG(!Thread::is_main_thread(), RID(), "TimerServer can only be changed from the main thread.");
    const RID rid = timer_owner.make_rid();
    emit_signal(SNAME("timer_registered"), rid);
    return rid;
}

void TimerServer::free_rid(const RID &p_timer) {
    if (!Thread::is_main_thread()) {
        // For example a TimerInstance released on another thread: the RID stays valid until then.
        callable_mp(this, &TimerServer::free_rid).call_deferred(p_timer);
        return;
    }
    TimerData *data = timer_owner.get_or_null(p_timer);
    ERR_FAIL_NULL(data);
    if (data->queued) {
        clocks[data->clock].stale++;
    }
    Ref<RefCounted> hold = data->hold;
    timer_owner.free(p_timer);
    emit_signal(SNAME("timer_unregistered"), p_timer);
    hold.unref();
```
<sub>[`scene/main/timer_server.cpp`, lines 278–299](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/main/timer_server.cpp#L278-L299)</sub>
<!-- /embed -->

- Every method that takes an `RID` starts with `get_or_null()` and `ERR_FAIL_NULL`: a bad handle is a message, never a crash.
- Want objects? Add a small `RefCounted` wrapper that frees the RID in its destructor (`TimerInstance`).

## Step 5: Per-frame work

- A server has no `_process`. Something calls it: `SceneTree::process_timers()` calls `TimerServer::process()`.

<!-- embed: scene/main/scene_tree.cpp#L796-L800 -->
```cpp
void SceneTree::process_timers(double p_delta, bool p_physics_frame) {
    // Truely (#379): Timer nodes and code timers live in TimerServer.
    if (TimerServer::get_singleton()) {
        TimerServer::get_singleton()->process(p_delta, Engine::get_singleton()->get_process_step(), p_physics_frame, paused || suspended);
    }
```
<sub>[`scene/main/scene_tree.cpp`, lines 796–800](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/main/scene_tree.cpp#L796-L800)</sub>
<!-- /embed -->

- Work only when there is something to do. Keep data in arrays (`LocalVector`), no allocation or `Variant` in that path.

## Step 6: Threads and the Web

- **Who may call it?** Main thread only (check `Thread::is_main_thread()`) or thread-safe with a `Mutex`.
- **Signals on the main thread.** From another thread use `call_deferred`, like `free_rid()` above.
- **Never print under a lock.** `ERR_*`, `WARN_*` and `print_*` take a global lock.
- **Web is single-threaded.** A server with a worker thread must also work without it. Files exist only in `user://` and the PCK.

## Watch out

- Typed API: enums, a `Resource` for options, `StringName` for names.
- Events, not polling: emit a signal when something changes.
- The server owns the memory. Callers get RIDs or copies, never pointers.
- New server = entry in [`GLOSSARY.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/GLOSSARY.md), a `Class-<Server>` page, a guide. Reasoning: [`truely/ARCHITECTURE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/ARCHITECTURE.md) (2.4, 3).
- Crash at startup in `get_singleton()->...` -> used before it is created.
- Crash or "leaked RID" at exit -> deleted too early, or RIDs not freed in the destructor.
- GDScript has no global -> `add_singleton()` missing or class not registered.
- TSAN or deadlock in CI -> `ERR_*`/`print_*` under a lock, or a signal from a worker thread.

## From GDScript, C# or GDExtension?

- **GDScript:** an **autoload** (Project Settings > Globals > Autoload). It is a node, so it gets `_process`.
- **C#:** the same with a C# script, or a plain static class.
- **GDExtension (C++):** closest to an engine server. Create the object in `initialize`, `Engine::get_singleton()->register_singleton("MyServer", obj)`, unregister and delete in `uninitialize`.
- Put it in the **engine** when every game needs it, when it must hook into the main loop, or when it must be fast with many instances.

## Checklist

- [ ] Right layer, includes only point downwards.
- [ ] `static singleton`, `get_singleton()`, set in constructor, cleared in destructor.
- [ ] `GDREGISTER_ABSTRACT_CLASS`, `memnew`, `add_singleton()`, `memdelete`.
- [ ] Many instances: `RID_Owner`, `free_rid()`, `get_or_null()` everywhere.
- [ ] Thread rules decided; works single-threaded (Web).
- [ ] Class reference, `--doctool` without a diff, C# glue regenerated.
- [ ] Tests in GDScript and C#: [How to test and check](How-To-Test-And-Check).

See also: [How to add a new Node or Resource](How-To-Nodes-And-Resources), [How to add Project Settings](How-To-Add-Project-Settings), [How to add a module](How-To-Add-A-Module), [Settings Servers](Settings-Servers), [Timers](Timers).
