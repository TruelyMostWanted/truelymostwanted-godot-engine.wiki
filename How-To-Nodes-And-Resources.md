# How to choose a class kind: Node, Resource, RefCounted or Object

Every new engine class starts with one choice: which base class? This page answers it in five questions, then lists the steps every kind shares. The kind guides ([Resource](How-To-Add-A-Resource), [Node](How-To-Add-A-Node), [RefCounted](How-To-Add-A-RefCounted), [Server](How-To-Add-A-Server)) build on it.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [The five questions](#the-five-questions)<br>
3\. [The kinds side by side](#the-kinds-side-by-side)<br>
4\. [Resource + Playback + Node](#resource--playback--node)<br>
5\. [Common steps for every kind](#common-steps-for-every-kind)<br>
&emsp;5.1\. [Names and file layout](#names-and-file-layout)<br>
&emsp;5.2\. [Bind methods, properties and enums](#bind-methods-properties-and-enums)<br>
&emsp;5.3\. [Register the class](#register-the-class)<br>
&emsp;5.4\. [Icon, class reference, tests](#icon-class-reference-tests)<br>
&emsp;5.5\. [Build and check](#build-and-check)<br>
6\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
7\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Answer the five questions below. The first "yes" wins.
2. Split a feature into parts: data, state of one use, scene link, shared state.
3. Follow the guide of each kind.
4. Do the common steps once per class: names, bindings, registration, icon, docs, test, build.

## The five questions
Ask them in this order. The first "yes" decides.

1. **Does it live in the scene tree?** It needs a place in the tree, `_process`, a transform or placement in the editor. → **Node**.
2. **Is it data you edit, save or share?** The Inspector shows it, it is saved as `.tres`, several users share it. Options are data too. → **Resource**.
3. **Is it the state of one use, a result or a handle?** A playback, the return value of a call, a running request. Nobody saves it. → **RefCounted**.
4. **Is it shared global state?** Registrations, devices, settings that the whole game reaches. → **Object** singleton, a **server**: [How to add a server](How-To-Add-A-Server).
5. **Is it only internal, hot-path data?** Many small entries, processed every frame, no script needs them one by one. → **plain C++ `struct`** in a `LocalVector` or `HashMap` inside one of the classes above. Not bound.

- The last one is the "data model under the hood": objects outside, arrays inside. Rules: [`truely/ARCHITECTURE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/ARCHITECTURE.md), sections 4.1 and 4.2.
- Never `Dictionary` for several results, never `Dictionary` for options ([`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md), 1.2a "Typed results", "Typed options").

## The kinds side by side
| Kind | Use it when | Don't use it when | Godot example | Fork example | Guide |
|---|---|---|---|---|---|
| `Resource` | Data: edited in the Inspector, saved, shared, options | It changes while it runs (position, timer) | `Animation`, `AudioStream` | `Cutscene`, `FlowGraph`, `SerializerOptions` | [Resource](How-To-Add-A-Resource) |
| `Node` | It lives in the scene: tree lifetime, process, transform, editor placement | It is only data or logic without the tree | `AudioStreamPlayer`, `AnimationPlayer` | `CutscenePlayer`, `FlowGraphPlayer` | [Node](How-To-Add-A-Node) |
| `RefCounted` | State of one use, typed results, handles | It must be saved (→ Resource) or shared globally (→ server) | `AudioStreamPlayback`, `Tween`, `KinematicCollision3D` | `FlowGraphPlayback`, `FilesManifestValidation`, `LoadRequest` | [RefCounted](How-To-Add-A-RefCounted) |
| `Object` (server) | One shared state for the whole game | Many short-lived things (→ RefCounted or RIDs) | `AudioServer`, `DisplayServer` | `PathPrefixServer`, `TimerServer` | [Server](How-To-Add-A-Server) |
| C++ `struct` | Internal hot-path data | A script must see it | `InstanceData` in the renderer | `TimerServer::TimerData`, `FlowGraph::Connection` | [RefCounted](How-To-Add-A-RefCounted#data-model-under-the-hood) |

- A `Control` is a Node too: [How to add a GUI Control](How-To-Add-A-GUI-Control).
- Full reasoning: [`truely/ARCHITECTURE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/ARCHITECTURE.md), section 2.

## Resource + Playback + Node
Something that is played or run gets three classes, not one.

- **Resource** holds the data. **Playback** (`RefCounted`) holds the state of one run. **Node** links both to the scene and forwards calls.
- Godot: `AudioStream` + `AudioStreamPlayback` + `AudioStreamPlayer`. Fork: `FlowGraph` + `FlowGraphPlayback` + `FlowGraphPlayer`.
- No playback needed when another node keeps the clock: `Cutscene` + `CutscenePlayer` drive an `AnimationPlayer` or `VideoStreamPlayer`.

## Common steps for every kind
The kind guides link here instead of repeating this.

### Names and file layout
- Class `PascalCase`, acronyms in capitals (`HTTPRequest`). C# turns them into `HttpRequest` by itself.
- Files `snake_case` like the class: `cutscene_player.h` + `.cpp`. Header starts with the license block and `#pragma once`.
- Methods, properties, signals `snake_case`. Bool property `skippable`, getter `is_skippable()`. Parameters `p_`, outputs `r_`.
- No type in the name: `DialogueSpeaker` / `DialogueSpeakers`, never `...List`.
- Search for clashes first: `grep -rn "class MyName\b" core scene servers modules editor`.
- No build file to edit: every `SCsub` picks up `*.cpp`. Only a new folder needs an `SCsub`.
- More: [`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md), 1.2 and 1.2a.

### Bind methods, properties and enums
- `GDCLASS(MyClass, Base)` first in the class, then a `static void _bind_methods()`.
- What you bind is the API: GDScript, C# (through the glue) and GDExtension see it. Unbound = invisible.
- Order: methods, then `ADD_PROPERTY` (type, name, hint, setter, getter), then signals, then enum constants.

<!-- embed: scene/resources/cutscene.cpp#L204-L205 -->
```cpp
ClassDB::bind_method(D_METHOD("set_skippable", "skippable"), &Cutscene::set_skippable);
ClassDB::bind_method(D_METHOD("is_skippable"), &Cutscene::is_skippable);
```
<sub>[`scene/resources/cutscene.cpp`, lines 204–205](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/scene/resources/cutscene.cpp#L204-L205)</sub>
<!-- /embed -->

<!-- embed: scene/resources/cutscene.cpp#L217 -->
```cpp
ADD_PROPERTY(PropertyInfo(Variant::BOOL, "skippable"), "set_skippable", "is_skippable");
```
<sub>[`scene/resources/cutscene.cpp`, line 217](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/scene/resources/cutscene.cpp#L217)</sub>
<!-- /embed -->

- Every bound enum needs this line outside the class, and values `UPPER_SNAKE_CASE` with a shared prefix and a `*_MAX`:

<!-- embed: scene/resources/cutscene.h#L87 -->
```cpp
VARIANT_ENUM_CAST(Cutscene::Source);
```
<sub>[`scene/resources/cutscene.h`, line 87](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/scene/resources/cutscene.h#L87)</sub>
<!-- /embed -->

### Register the class
- One line in the `register_*_types()` of the folder, plus the include. Mark it with `// Fork: ... (#issue)`.

<!-- embed: scene/register_scene_types.cpp#L551-L552 -->
```cpp
GDREGISTER_CLASS(Cutscene); // Fork: cutscenes (#486).
GDREGISTER_CLASS(CutscenePlayer);
```
<sub>[`scene/register_scene_types.cpp`, lines 551–552](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/scene/register_scene_types.cpp#L551-L552)</sub>
<!-- /embed -->

| Macro | Means | Example |
|---|---|---|
| `GDREGISTER_CLASS` | Normal: scripts can `new()` it | `Cutscene` |
| `GDREGISTER_ABSTRACT_CLASS` | Nobody calls `new()`; the engine hands it out | `SceneTreeTimer`, `TimerServer` |
| `GDREGISTER_VIRTUAL_CLASS` | Scripts extend it and override its `_` virtuals | `MultiplayerAPIExtension` |
| `GDREGISTER_INTERNAL_CLASS` | Engine-only helper, hidden from scripts and docs | |

### Icon, class reference, tests
- **Icon:** 16x16 SVG named like the class in [`editor/icons/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/icons), or `modules/<name>/icons/`. Without it the parent's icon shows. More: [How to add icons](How-To-Add-Icons-And-Theme).
- **Class reference:** build, then generate the skeleton and fill every `<description>` in English. A second run must show no diff. Model: [`doc/classes/Cutscene.xml`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/doc/classes/Cutscene.xml). More: [How to update documentation](How-To-Update-Documentation).

```bash
<editor> --headless --doctool .
```
(`<editor>` = `bin/godot.windows.editor.x86_64.mono.exe`, `bin/godot.linuxbsd.editor.x86_64.mono` or `bin/godot.macos.editor.arm64.mono`; same on all systems)

- **Test:** a `tests/<folder>/test_<name>.cpp` with this line is picked up. Model: [`tests/scene/test_cutscene.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/tests/scene/test_cutscene.cpp).

<!-- embed: tests/scene/test_cutscene.cpp#L33 -->
```cpp
TEST_FORCE_LINK(test_cutscene)
```
<sub>[`tests/scene/test_cutscene.cpp`, line 33](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/tests/scene/test_cutscene.cpp#L33)</sub>
<!-- /embed -->

### Build and check
1. `./truely/build.ps1 module_mono_enabled=yes` (Linux/macOS: plain `scons`, see [How-To-Build-Locally](How-To-Build-Locally#step-3-build-the-editor-with-net)).
2. Regenerate the C# glue and build the assemblies ([`truely/FEATURE-WORKFLOW.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/FEATURE-WORKFLOW.md), section 3).
3. `bin/<exe> --headless --test --test-case="*MyClass*"`.
4. `--doctool` again: no diff.
5. Add GDScript and C# checks in the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing). More: [How to test and check](How-To-Test-And-Check).

## From GDScript, C# or GDExtension?
All four kinds can also live in *your project* instead of the engine.

- **GDScript:** `class_name` + `extends Node` / `Resource` / `RefCounted`; `@export` for properties, `@icon` for the icon.
- **C#:** `public partial class` + `[GlobalClass]`, `[Export]`, `[Icon]`.
- **C++ (GDExtension):** same code as the engine (`GDCLASS`, `_bind_methods()`), registered in your `initialize` function.
- Put it in the **engine** when every game needs it, when it needs unbound internals, or when it is a hot path.

## Checklist
- [ ] Five questions answered; each part of the feature has its kind.
- [ ] Played things split into Resource + Playback + Node.
- [ ] No `Dictionary` for results or options; hot-path data in plain structs.
- [ ] Names checked for clashes; everything public bound; registered.
- [ ] Icon, class reference without `--doctool` diff, unit test.
- [ ] C# glue regenerated; checks in GDScript **and** C#.
- [ ] Entry in [`GLOSSARY.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/GLOSSARY.md); wiki pages `Class-<Class>` and a guide.

See also: [How to add a Resource](How-To-Add-A-Resource), [How to add a Node](How-To-Add-A-Node), [How to add a RefCounted](How-To-Add-A-RefCounted), [How to add a server](How-To-Add-A-Server), [How to add a module](How-To-Add-A-Module).
