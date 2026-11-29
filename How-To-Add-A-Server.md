# How to add a Server (singleton)

A **server** is one object for the whole game that owns shared state: `AudioServer`, `RenderingServer`, and in this fork `PathPrefixServer`, `TimerServer` or the settings servers. You call it from anywhere (`TimerServer.timer_create()`), without a node in the scene. This page shows how to add one, using [`TimerServer`](Class-TimerServer) (#379) and [`PathPrefixServer`](Class-PathPrefixServer) as the models to copy.

Code links point to a fixed commit, so the line numbers stay correct even when the files change later.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Server, Resource or Node?](#server-resource-or-node)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Names and file layout](#names-and-file-layout)<br>
5\. [Step by step](#step-by-step)<br>
&emsp;5.1\. [The class](#the-class)<br>
&emsp;5.2\. [Bind the API](#bind-the-api)<br>
&emsp;5.3\. [Create it, register it, delete it](#create-it-register-it-delete-it)<br>
&emsp;5.4\. [Many instances: RIDs](#many-instances-rids)<br>
&emsp;5.5\. [Per-frame work](#per-frame-work)<br>
&emsp;5.6\. [Threads and the Web](#threads-and-the-web)<br>
6\. [Our rules for servers](#our-rules-for-servers)<br>
7\. [Can I do this from GDScript, C# or GDExtension?](#can-i-do-this-from-gdscript-c-or-gdextension)<br>
8\. [Checklist and common mistakes](#checklist-and-common-mistakes)
<!-- /toc -->

## How it works

A server is a plain C++ class that inherits `Object`. Exactly one instance exists: the engine creates it at startup, stores a pointer in a static `singleton` field, and registers it with `Engine` under a name. From then on:

- C++ calls `TimerServer::get_singleton()->...`.
- GDScript sees a global `TimerServer`.
- C# gets a static class `TimerServer` with the API, plus a type `TimerServerInstance` for signals and references (made by the glue generator).
- GDExtension gets it through `Engine.get_singleton("TimerServer")`.

When a server manages **many things** (timers, sounds, bodies), it doesn't hand out an object per thing. It hands out an **`RID`**, a small handle, and keeps the data itself in tight arrays. That's how Godot's `RenderingServer` and `PhysicsServer` work, and it's why servers can be fast.

## Server, Resource or Node?

| You need ... | Use |
|---|---|
| state that the whole game shares (registrations, devices, settings, a pool of timers) | **Server** |
| data you edit in the Inspector and save | Resource, see [How to add a new Node or Resource](How-To-Nodes-And-Resources) |
| something placed in a scene | Node (it may use a server under the hood, like `Timer` uses `TimerServer`) |

A good server is the **only way** to its state. Nodes and resources talk to the server; they don't keep a second copy.

## Where the files go

Pick the lowest layer the server needs. Code may only depend **downwards**: `core` ← `servers` ← `scene` ← `editor`.

| Folder | When | Registered in | Example |
|---|---|---|---|
| `core/io/`, `core/...` | needs only core types (paths, files, variants) | `core/register_core_types.cpp` | `core/io/path_prefix_server.*` |
| `servers/<area>/` | low-level, no scene types | `servers/register_server_types.cpp` | `servers/settings/audio_bus_settings_server.*` |
| `scene/main/`, `scene/audio/` | needs nodes, resources or `SceneTree` | `scene/register_scene_types.cpp` (`register_scene_singletons()`) | `scene/main/timer_server.*`, `scene/audio/audio_mixer_server.*` |
| `modules/<name>/` | part of an optional module | the module's `register_types.cpp` | see [How to add a module](How-To-Add-A-Module) |

`AudioMixerServer` lives in `scene/audio/` and not in `servers/` because it needs `AudioStream`, which is a scene type. When in doubt, look at what you `#include`.

## Names and file layout

- Class `<Thing>Server`, files `<thing>_server.h` / `.cpp`. Acronyms stay capital (`TTSServer`); C# makes `TtsServer`.
- Methods on one handle start with the thing: `timer_create()`, `timer_set_name(rid, ...)`, `timer_start(rid)`. Freeing is `free_rid(rid)`, like in Godot's servers.
- Pairs are symmetric: `register_*` / `unregister_*`, `add_*` / `remove_*`.
- Data that the user edits (an options object, a layout) is a `Resource` next to it (`TimerInfo`, `AudioMixerLayout`), not a `Dictionary`.

## Step by step

### The class

The header of `TimerServer`, [`scene/main/timer_server.h` (lines 47–62 and 140–160)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/main/timer_server.h#L47-L62), shortened:

```cpp
class TimerServer : public Object {
	GDCLASS(TimerServer, Object);

public:
	enum TimerEvent {
		TIMER_EVENT_STARTED,
		TIMER_EVENT_STOPPED,
		// ...
	};

private:
	static TimerServer *singleton; // 1. The one instance.

protected:
	static void _bind_methods();

public:
	static TimerServer *get_singleton(); // 2. How everyone reaches it.

	RID timer_create();                  // 3. Handles instead of objects.
	void free_rid(const RID &p_timer);
	void timer_start(const RID &p_timer);
	// ...

	TimerServer();
	~TimerServer();
};
```

The `.cpp` sets the pointer in the constructor, [`timer_server.cpp` (lines 42–46 and 762–766)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/main/timer_server.cpp#L42-L46):

```cpp
TimerServer *TimerServer::singleton = nullptr;

TimerServer *TimerServer::get_singleton() {
	return singleton;
}

TimerServer::TimerServer() {
	singleton = this;
	// ...
}
```

In the destructor, free everything that is still owned (see the RID section) and set `singleton = nullptr`.

### Bind the API

Same as for any class: every public method, signal and enum goes into `_bind_methods()`. See [`timer_server.cpp` (lines 692–698 and 735–736)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/main/timer_server.cpp#L692-L698):

```cpp
void TimerServer::_bind_methods() {
	ClassDB::bind_method(D_METHOD("timer_create"), &TimerServer::timer_create);
	ClassDB::bind_method(D_METHOD("free_rid", "timer"), &TimerServer::free_rid);
	ClassDB::bind_method(D_METHOD("timer_set_info", "timer", "info", "include_clock"), &TimerServer::timer_set_info, DEFVAL(true));
	// ...
	ADD_SIGNAL(MethodInfo("timer_registered", PropertyInfo(Variant::RID, "timer")));
	ADD_SIGNAL(MethodInfo("timer_unregistered", PropertyInfo(Variant::RID, "timer")));
}
```

### Create it, register it, delete it

Three places, all in the `register_*_types.cpp` of your layer. For `TimerServer` in [`scene/register_scene_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/register_scene_types.cpp#L1610-L1612):

```cpp
// 1. A static pointer at the top of the file (line 415).
static TimerServer *timer_server = nullptr;

// 2. In register_scene_singletons() (lines 1610–1612): register the class, create the one instance, name it.
GDREGISTER_ABSTRACT_CLASS(TimerServer);
timer_server = memnew(TimerServer);
Engine::get_singleton()->add_singleton(Engine::Singleton("TimerServer", TimerServer::get_singleton()));

// 3. In unregister_scene_types() (lines 1487–1490): delete it.
if (timer_server) {
	memdelete(timer_server);
	timer_server = nullptr;
}
```

- `GDREGISTER_ABSTRACT_CLASS` means scripts cannot create a second `TimerServer` with `new()`. That's what you want for a singleton. (`PathPrefixServer` uses `GDREGISTER_CLASS`; both work, abstract is the safer choice.)
- `PathPrefixServer` shows the same three steps in core: [`core/register_core_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/core/register_core_types.cpp#L501) line 464 (`GDREGISTER_CLASS`), line 501 (`memnew`, early, "before anything resolves a path"), line 572 (`add_singleton`), line 630 (`memdelete`).
- **Order matters.** Create the server before anything that uses it, delete it after everything that uses it.

### Many instances: RIDs

If your server manages many things, store them in an `RID_Owner` and give out `RID`s. `TimerServer` keeps all timers in [`timer_owner` (line 123)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/main/timer_server.h#L123), with a `TimerData` struct per timer ([line 72](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/main/timer_server.h#L72)):

```cpp
mutable RID_Owner<TimerData> timer_owner;
```

Creating and freeing, [`timer_server.cpp` (lines 278–299)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/main/timer_server.cpp#L278-L299):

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
	// ...
	timer_owner.free(p_timer);
	emit_signal(SNAME("timer_unregistered"), p_timer);
}
```

Every method that takes an `RID` starts with `get_or_null()` and an `ERR_FAIL_NULL`: a wrong or freed handle is an error message, never a crash. Users who prefer objects get a small `RefCounted` wrapper that holds the RID and frees it in its destructor (`TimerInstance` does this).

### Per-frame work

A server has no `_process`. Something has to call it. `TimerServer::process()` is called by `SceneTree::process_timers()` ([`scene_tree.cpp` line 796](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/main/scene_tree.cpp#L796)). Only do per-frame work when there is something to do, keep the data in arrays (`LocalVector`), and don't allocate or use `Dictionary`/`Variant` in that path.

### Threads and the Web

- **Decide who may call it.** Main thread only (like `TimerServer`: check with `Thread::is_main_thread()`), or thread-safe with a `Mutex`.
- **Signals always on the main thread.** If something happens on another thread (a loader, an OS callback), forward it with `call_deferred`, as `free_rid()` does above.
- **Never print while holding a lock.** `ERR_*`, `WARN_*` and `print_*` take a global lock; collect the error, unlock, then print.
- **The Web export is single-threaded by default.** A server that needs a worker thread must also work without one (do the work in small pieces per frame instead). Files exist only in `user://` and the PCK.

## Our rules for servers

- Typed API: enums instead of strings, a `Resource` for options instead of a `Dictionary`, `StringName` for names.
- Events instead of polling: emit a signal when something changes, so nobody has to ask every frame.
- The server owns the memory. Callers get RIDs or copies, never pointers into the server.
- New server = entry in [`GLOSSARY.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/GLOSSARY.md), `Class-<Server>` wiki page, a guide.

Full reasoning: [`truely/ARCHITECTURE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/ARCHITECTURE.md) (sections 2.4 and 3) and [`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md) (section 1.3).

## Can I do this from GDScript, C# or GDExtension?

Yes, with limits: a script "server" is an object your project creates, not part of every project.

**GDScript**: an **autoload** (Project Settings > Globals > Autoload) is the usual way. It's a node in the tree, so it also gets `_process`.
```gdscript
# res://my_timer_server.gd, added as autoload "MyTimerServer"
extends Node

signal timer_registered(id: int)

var _timers: Dictionary[int, float] = {}
var _next_id := 1

func timer_create() -> int:
	var id := _next_id
	_next_id += 1
	_timers[id] = 0.0
	timer_registered.emit(id)
	return id
```

**C#**: the same autoload with a C# script, or a plain static class if you don't need signals or the scene tree.
```csharp
using Godot;

public partial class MyTimerServer : Node
{
    public static MyTimerServer Singleton { get; private set; }

    public override void _EnterTree()
    {
        Singleton = this;
    }
}
```

**C++ (GDExtension)**: the closest to an engine server. Create the object in your `initialize` function and register it with `Engine::get_singleton()->register_singleton("MyServer", my_server)`; unregister and delete it in `uninitialize`. GDScript can then call `MyServer.method()` directly.

Put it in the **engine** when every game should have it, when it must hook into the main loop (`SceneTree`, audio thread) or when it must be fast with many instances (RIDs, arrays).

## Checklist and common mistakes

- [ ] Right layer (`core` / `servers` / `scene` / module), includes only point downwards.
- [ ] `static singleton`, `get_singleton()`, set in the constructor, cleared in the destructor.
- [ ] Registered (`GDREGISTER_ABSTRACT_CLASS`), created, `add_singleton()`, deleted in `unregister_*`.
- [ ] Many instances → `RID_Owner`, `free_rid()`, every RID method checks `get_or_null()`.
- [ ] Thread rules decided; signals on the main thread; no printing under a lock; works single-threaded (Web).
- [ ] Class reference XML, `--doctool` without a diff, C# glue regenerated (C# shows `TimerServer` and `TimerServerInstance`).
- [ ] Unit tests and checks in GDScript and C# in the test project, see [How to test and check](How-To-Test-And-Check).

Typical errors:

- *Crash at startup in `get_singleton()->...`* → something uses the server before it is created. Create it earlier or move the caller.
- *Crash at exit* → deleted before something that still uses it, or RIDs not freed in the destructor ("leaked RID" messages).
- *GDScript doesn't see the global* → `add_singleton()` missing, or the class is not registered.
- *TSAN or deadlock reports in CI* → `ERR_*`/`print_*` while holding a lock, or a signal emitted from a worker thread.

See also: [How to add a new Node or Resource](How-To-Nodes-And-Resources), [How to add a Project Setting](How-To-Add-Project-Settings), [How to add a module](How-To-Add-A-Module), [Settings Servers](Settings-Servers), [Timers](Timers).
