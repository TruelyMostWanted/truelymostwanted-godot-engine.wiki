# How to add a new Node or Resource

A **Resource** is data you edit in the Inspector and save as a file. A **Node** lives in a scene. This page adds one of each, copying the pair [`Cutscene`](Class-Cutscene) (Resource) and [`CutscenePlayer`](Class-CutscenePlayer) (Node) from issue #486.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Resource or Node?](#resource-or-node)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Naming](#naming)<br>
5\. [Step 1: Write the header](#step-1-write-the-header)<br>
6\. [Step 2: Write the setters](#step-2-write-the-setters)<br>
7\. [Step 3: Bind methods, properties and enums](#step-3-bind-methods-properties-and-enums)<br>
8\. [Step 4: Register the class](#step-4-register-the-class)<br>
9\. [Step 5: A Node differs in three ways](#step-5-a-node-differs-in-three-ways)<br>
10\. [Step 6: Icon, class reference, tests](#step-6-icon-class-reference-tests)<br>
11\. [Step 7: Build and check](#step-7-build-and-check)<br>
12\. [Watch out](#watch-out)<br>
13\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
14\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Pick the kind: data → Resource, lives in the tree → Node.
2. Write the header and the `.cpp` in the right folder.
3. Bind methods, properties, enums and signals in `_bind_methods()`.
4. Register it with `GDREGISTER_CLASS`.
5. Add icon, class reference XML and a unit test.
6. Build, regenerate the C# glue, run tests and `--doctool`.

## Resource or Node?
Ask one question: **does it need the scene tree?**

| You want | Use | Example in this fork |
|---|---|---|
| Data you edit and save as `.tres` | `Resource` | `Cutscene`, `FlowGraph`, `SpriteSheet` |
| State of one *use* of the data (time, step) | `RefCounted` (playback) | `FlowGraphPlayback` |
| `_process`, a transform, a place in the tree | `Node` | `CutscenePlayer`, `SubtitlePlayer` |
| Shared state for the whole game | Server (singleton) | `PathPrefixServer` |

- Most features are **Resource + Node**: the Resource holds data, the Node is a thin bridge that plays it.
- Reasoning: [`truely/ARCHITECTURE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/ARCHITECTURE.md), section 2.

## Where the files go
| What | Where |
|---|---|
| Resources | [`scene/resources/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/scene/resources) |
| Nodes (general) | [`scene/main/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/scene/main) |
| Nodes for 2D, 3D, GUI | [`scene/2d/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/scene/2d), [`scene/3d/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/scene/3d), [`scene/gui/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/scene/gui) |
| Optional feature | [`modules/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules) `<name>/` with its own `register_types.cpp` |
| Registration | [`scene/register_scene_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/register_scene_types.cpp) |
| Class reference | [`doc/classes/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/doc/classes) `<Class>.xml` |
| Icon | [`editor/icons/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/icons) `<Class>.svg` |
| Unit tests | [`tests/scene/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/tests/scene) `test_<name>.cpp` |

- No build file to edit: every `SCsub` already picks up `*.cpp`. Only a new folder needs an `SCsub` (copy a sibling's).

## Naming
- Class `PascalCase`, acronyms in capitals (`HTTPRequest`). C# turns them into `HttpRequest` by itself.
- Files `snake_case`, same name as the class: `cutscene_player.h` + `.cpp`. Header starts with the license block and `#pragma once`.
- Methods, properties, signals `snake_case`. Bool property `skippable`, getter `is_skippable()`.
- Enum values `UPPER_SNAKE_CASE` with a shared prefix and a `*_MAX` at the end.
- No type in the name: `DialogueSpeaker` / `DialogueSpeakers`, never `...List`.
- Search for clashes first: `grep -rn "class MyName\b" core scene servers modules editor`.
- More: [`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md), 1.2 and 1.2a.

## Step 1: Write the header
- `GDCLASS` first, then public enums, private data with defaults, `_bind_methods()`, setters and getters.
- Parameters start with `p_`, output parameters with `r_`.
- A Resource holds **data only**. No timer, no "current position": that goes in the Node or a playback.

<!-- embed: scene/resources/cutscene.h#L40-L66 -->
```cpp
class Cutscene : public Resource {
    GDCLASS(Cutscene, Resource);

public:
    enum Source {
        SOURCE_NONE,
        SOURCE_ANIMATION,
        SOURCE_SCENE,
        SOURCE_VIDEO,
        SOURCE_MAX,
    };

private:
    String scene_path;
    StringName animation;
    String video_path;
    PackedStringArray video_audio_locales;
    bool skippable = true;
    double skip_hold_time = 0.0;

protected:
    static void _bind_methods();
    void _validate_property(PropertyInfo &p_property) const;
    static HashMap<StringName, double> _read_scene_animations(const String &p_scene_path, StringName &r_autoplay);

public:
    void set_scene_path(const String &p_path);
```
<sub>[`scene/resources/cutscene.h`, lines 40–66](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/resources/cutscene.h#L40-L66)</sub>
<!-- /embed -->

- Every bound enum needs this line, outside the class:

<!-- embed: scene/resources/cutscene.h#L87 -->
```cpp
VARIANT_ENUM_CAST(Cutscene::Source);
```
<sub>[`scene/resources/cutscene.h`, line 87](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/resources/cutscene.h#L87)</sub>
<!-- /embed -->

## Step 2: Write the setters
- Every Resource setter calls `emit_changed()`. The Inspector, previews and Nodes listen to it.

<!-- embed: scene/resources/cutscene.cpp#L63-L66 -->
```cpp
void Cutscene::set_skippable(bool p_skippable) {
    skippable = p_skippable;
    emit_changed();
}
```
<sub>[`scene/resources/cutscene.cpp`, lines 63–66](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/resources/cutscene.cpp#L63-L66)</sub>
<!-- /embed -->

## Step 3: Bind methods, properties and enums
- What you bind is the API. GDScript sees it, C# gets it through the glue, GDExtension sees it. Unbound = invisible.
- Order: methods, then `ADD_PROPERTY` (type, name, hint, setter, getter), then enum constants.

<!-- embed: scene/resources/cutscene.cpp#L195-L225 -->
```cpp
void Cutscene::_bind_methods() {
    ClassDB::bind_method(D_METHOD("set_scene_path", "path"), &Cutscene::set_scene_path);
    ClassDB::bind_method(D_METHOD("get_scene_path"), &Cutscene::get_scene_path);
    ClassDB::bind_method(D_METHOD("set_animation", "animation"), &Cutscene::set_animation);
    ClassDB::bind_method(D_METHOD("get_animation"), &Cutscene::get_animation);
    ClassDB::bind_method(D_METHOD("set_video_path", "path"), &Cutscene::set_video_path);
    ClassDB::bind_method(D_METHOD("get_video_path"), &Cutscene::get_video_path);
    ClassDB::bind_method(D_METHOD("set_video_audio_locales", "locales"), &Cutscene::set_video_audio_locales);
    ClassDB::bind_method(D_METHOD("get_video_audio_locales"), &Cutscene::get_video_audio_locales);
    ClassDB::bind_method(D_METHOD("set_skippable", "skippable"), &Cutscene::set_skippable);
    ClassDB::bind_method(D_METHOD("is_skippable"), &Cutscene::is_skippable);
    ClassDB::bind_method(D_METHOD("set_skip_hold_time", "seconds"), &Cutscene::set_skip_hold_time);
    ClassDB::bind_method(D_METHOD("get_skip_hold_time"), &Cutscene::get_skip_hold_time);
    ClassDB::bind_method(D_METHOD("get_source"), &Cutscene::get_source);
    ClassDB::bind_method(D_METHOD("get_video_audio_track"), &Cutscene::get_video_audio_track);
    ClassDB::bind_method(D_METHOD("get_length"), &Cutscene::get_length);
    ClassDB::bind_method(D_METHOD("validate"), &Cutscene::validate);

    ADD_PROPERTY(PropertyInfo(Variant::STRING_NAME, "animation"), "set_animation", "get_animation");
    ADD_PROPERTY(PropertyInfo(Variant::STRING, "scene_path", PROPERTY_HINT_FILE, "*.tscn,*.scn"), "set_scene_path", "get_scene_path");
    ADD_PROPERTY(PropertyInfo(Variant::STRING, "video_path", PROPERTY_HINT_FILE, "*.ogv,*.tres,*.res"), "set_video_path", "get_video_path");
    ADD_PROPERTY(PropertyInfo(Variant::PACKED_STRING_ARRAY, "video_audio_locales", PROPERTY_HINT_TYPE_STRING, vformat("%d/%d:", Variant::STRING, PROPERTY_HINT_LOCALE_ID)), "set_video_audio_locales", "get_video_audio_locales");
    ADD_PROPERTY(PropertyInfo(Variant::BOOL, "skippable"), "set_skippable", "is_skippable");
    ADD_PROPERTY(PropertyInfo(Variant::FLOAT, "skip_hold_time", PROPERTY_HINT_RANGE, "0,10,0.05,or_greater,suffix:s"), "set_skip_hold_time", "get_skip_hold_time");

    BIND_ENUM_CONSTANT(SOURCE_NONE);
    BIND_ENUM_CONSTANT(SOURCE_ANIMATION);
    BIND_ENUM_CONSTANT(SOURCE_SCENE);
    BIND_ENUM_CONSTANT(SOURCE_VIDEO);
    BIND_ENUM_CONSTANT(SOURCE_MAX);
}
```
<sub>[`scene/resources/cutscene.cpp`, lines 195–225](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/resources/cutscene.cpp#L195-L225)</sub>
<!-- /embed -->

The hint decides the Inspector field:

| Hint | Inspector shows | Hint string |
|---|---|---|
| `PROPERTY_HINT_RANGE` | slider / spin box | `"0,10,0.05,or_greater,suffix:s"` |
| `PROPERTY_HINT_ENUM` | drop-down | `"Plain,Godot Variant"` |
| `PROPERTY_HINT_FILE` / `_DIR` | path + dialog | `"*.tscn,*.scn"` |
| `PROPERTY_HINT_RESOURCE_TYPE` | resource picker | `"Cutscene"` |
| `PROPERTY_HINT_NODE_PATH_VALID_TYPES` | node picker | `"AnimationPlayer"` |
| `PROPERTY_HINT_INPUT_NAME` | input action picker | `"show_builtin,loose_mode"` |

- Property names are the keys in `.tres`, JSON, INI and CSV. Renaming later breaks saved files.
- Hints that change at runtime: override `_validate_property()` and call `notify_property_list_changed()` in the setter it depends on.

<!-- embed: scene/resources/cutscene.cpp#L156-L172 -->
```cpp
void Cutscene::_validate_property(PropertyInfo &p_property) const {
    if (p_property.name != "animation") {
        return;
    }
    // A text field with suggestions (no StringName "&" prefix label): the animations of the scene, if one is set.
    p_property.hint = PROPERTY_HINT_ENUM_SUGGESTION;
    if (Engine::get_singleton()->is_editor_hint() && !scene_path.is_empty()) {
        StringName autoplay;
        const HashMap<StringName, double> animations = _read_scene_animations(scene_path, autoplay);
        PackedStringArray names;
        for (const KeyValue<StringName, double> &kv : animations) {
            names.push_back(kv.key);
        }
        names.sort();
        p_property.hint_string = String(",").join(names);
    }
}
```
<sub>[`scene/resources/cutscene.cpp`, lines 156–172](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/resources/cutscene.cpp#L156-L172)</sub>
<!-- /embed -->

## Step 4: Register the class
- One line in `register_scene_types()`, plus the include at the top.
- `GDREGISTER_CLASS`: normal. `GDREGISTER_ABSTRACT_CLASS`: nobody creates it. `GDREGISTER_VIRTUAL_CLASS`: scripts may extend it.
- Mark your lines with `// Fork: ... (#issue)`. Merges with Godot get easier.

<!-- embed: scene/register_scene_types.cpp#L551-L552 -->
```cpp
GDREGISTER_CLASS(Cutscene); // Fork: cutscenes (#486).
GDREGISTER_CLASS(CutscenePlayer);
```
<sub>[`scene/register_scene_types.cpp`, lines 551–552](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/register_scene_types.cpp#L551-L552)</sub>
<!-- /embed -->

## Step 5: A Node differs in three ways
Header, `_bind_methods()` and registration are the same. See [`scene/main/cutscene_player.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/main/cutscene_player.h) and [`.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/main/cutscene_player.cpp).

- **Notifications** replace `_process()` and `_exit_tree()`.
- Use the `INTERNAL_` variants (`set_process_internal(true)`), so a user script that overrides `_process` cannot switch your logic off.
- Process only while there is work to do.

<!-- embed: scene/main/cutscene_player.cpp#L349-L366 -->
```cpp
void CutscenePlayer::_notification(int p_what) {
    switch (p_what) {
        case NOTIFICATION_INTERNAL_PROCESS: {
            if (!holding || (!playing && !play_queued)) {
                return;
            }
            hold_time += get_process_delta_time();
            const double ratio = MIN(hold_time / _get_current()->get_skip_hold_time(), 1.0);
            emit_signal(SNAME("skip_progress"), ratio);
            if (ratio >= 1.0) {
                skip();
            }
        } break;
        case NOTIFICATION_EXIT_TREE: {
            stop();
        } break;
    }
}
```
<sub>[`scene/main/cutscene_player.cpp`, lines 349–366](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/main/cutscene_player.cpp#L349-L366)</sub>
<!-- /embed -->

- **NodePaths**, not pointers, point at other nodes. The picker is limited to a type.

<!-- embed: scene/main/cutscene_player.cpp#L393-L394 -->
```cpp
ADD_PROPERTY(PropertyInfo(Variant::NODE_PATH, "animation_player", PROPERTY_HINT_NODE_PATH_VALID_TYPES, "AnimationPlayer"), "set_animation_player", "get_animation_player");
ADD_PROPERTY(PropertyInfo(Variant::NODE_PATH, "video_player", PROPERTY_HINT_NODE_PATH_VALID_TYPES, "VideoStreamPlayer"), "set_video_player", "get_video_player");
```
<sub>[`scene/main/cutscene_player.cpp`, lines 393–394](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/main/cutscene_player.cpp#L393-L394)</sub>
<!-- /embed -->

- **Signals** let the game react. Fire with `emit_signal(SNAME("finished"))`.

<!-- embed: scene/main/cutscene_player.cpp#L399-L402 -->
```cpp
ADD_SIGNAL(MethodInfo("started"));
ADD_SIGNAL(MethodInfo("skip_progress", PropertyInfo(Variant::FLOAT, "ratio")));
ADD_SIGNAL(MethodInfo("skipped"));
ADD_SIGNAL(MethodInfo("finished"));
```
<sub>[`scene/main/cutscene_player.cpp`, lines 399–402](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/main/cutscene_player.cpp#L399-L402)</sub>
<!-- /embed -->

## Step 6: Icon, class reference, tests
- **Icon:** 16x16 SVG named like the class in [`editor/icons/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/icons). Without it the parent's icon shows.
- **Class reference:** build, then generate the skeleton and fill every `<description>` in English. Write `>` as `&gt;`. A second run must show no diff.
- Model: [`doc/classes/Cutscene.xml`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/doc/classes/Cutscene.xml).

```bash
bin/godot.windows.editor.x86_64.mono.exe --headless --doctool .
```

- **Test:** `TEST_FORCE_LINK(test_<name>)` is all it takes to be picked up. Model: [`tests/scene/test_cutscene.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/tests/scene/test_cutscene.cpp).

<!-- embed: tests/scene/test_cutscene.cpp#L33 -->
```cpp
TEST_FORCE_LINK(test_cutscene)
```
<sub>[`tests/scene/test_cutscene.cpp`, line 33](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/tests/scene/test_cutscene.cpp#L33)</sub>
<!-- /embed -->

## Step 7: Build and check
1. `./truely/build.ps1 module_mono_enabled=yes`.
2. Regenerate the glue: `bin/<exe> --headless --generate-mono-glue modules/mono/glue`, then build the assemblies ([`FEATURE-WORKFLOW.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/FEATURE-WORKFLOW.md), section 3).
3. `bin/<exe> --headless --test --test-case="*Cutscene*"`.
4. `--doctool` again: no diff.
5. Editor: **Add Node** / **New Resource** list it with the icon; **F1** shows the reference.
6. Add GDScript and C# checks in the [test project](https://github.com/TruelyMostWanted/godot-custom-build-project).

## Watch out
- *"Class not found"* → `GDREGISTER_CLASS` missing, or its file was not rebuilt.
- *Property is not saved* → no setter/getter pair in `ADD_PROPERTY`.
- *C# misses the new method* → glue not regenerated.
- *CI "Check for class reference updates"* → `--doctool` diff not committed.

## From GDScript, C# or GDExtension?
Yes, all three add Nodes and Resources. They live in *your project*, not in the engine.

- **GDScript:** `class_name`, `@icon`, `@export`.
- **C#:** `[GlobalClass]`, `[Icon]`, `[Export]`, class must be `partial`.
- **C++ (GDExtension):** same code as the engine (`GDCLASS`, `_bind_methods()`, `ADD_PROPERTY`), registered in your `initialize` function; includes from `godot_cpp/`.

```gdscript
@icon("res://icons/cutscene.svg")
class_name MyCutscene
extends Resource

@export var skippable: bool = true
```

```csharp
[GlobalClass, Icon("res://icons/cutscene.svg")]
public partial class MyCutscene : Resource
{
    [Export] public bool Skippable { get; set; } = true;
}
```

- Put it in the **engine** when every game needs it, when it needs unbound internals, or when it is a hot path.

## Checklist
- [ ] Right kind: Resource for data, Node only if it lives in the scene.
- [ ] Every Resource setter calls `emit_changed()`.
- [ ] Every public method, property, signal and enum value is bound; `VARIANT_ENUM_CAST` per enum.
- [ ] Registered with `GDREGISTER_CLASS`, include added.
- [ ] `doc/classes/<Class>.xml` filled, `--doctool` without diff.
- [ ] Icon, unit test with `TEST_FORCE_LINK`.
- [ ] C# glue regenerated; checks in GDScript **and** C#.
- [ ] Entry in [`GLOSSARY.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/GLOSSARY.md); wiki pages `Class-<Class>` and a guide.

See also: [How to add a dock](How-To-Add-A-Dock), [How to change the Inspector of a Resource](How-To-Customize-The-Inspector).
