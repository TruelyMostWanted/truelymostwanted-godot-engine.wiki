# How to add a Resource

A **Resource** is data: you edit it in the Inspector, save it as `.tres` and share it between scenes. This page adds one, copying [`Cutscene`](Class-Cutscene) (issue #486). First check the kind: [How to choose a class kind](How-To-Nodes-And-Resources).

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [When yes, when no](#when-yes-when-no)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Step 1: Write the header](#step-1-write-the-header)<br>
5\. [Step 2: Setters call `emit_changed()`](#step-2-setters-call-emit_changed)<br>
6\. [Step 3: Bind properties with hints](#step-3-bind-properties-with-hints)<br>
7\. [Step 4: Hints that change](#step-4-hints-that-change)<br>
8\. [Step 5: Decide what is stored](#step-5-decide-what-is-stored)<br>
9\. [Step 6: A collection of resources](#step-6-a-collection-of-resources)<br>
10\. [Step 7: Keep runtime state out](#step-7-keep-runtime-state-out)<br>
11\. [Watch out](#watch-out)<br>
12\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
13\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Check that it really is data (list below).
2. Write the header: private data with defaults, setters, getters.
3. Every setter calls `emit_changed()`.
4. Bind properties with the right hint; hide storage-only ones from the Inspector.
5. Keep runtime state out: it goes in a playback or a node.
6. Do the [common steps](How-To-Nodes-And-Resources#common-steps-for-every-kind): register, icon, docs, test, build.

## When yes, when no
Use a Resource when …
- you edit it in the Inspector and save it as `.tres` / `.res`.
- several scenes or nodes share the same instance.
- it is an asset: a cutscene, a graph, a sprite sheet, a list of speakers.
- it is **options** for a call (`SerializerOptions`): typed properties, not a `Dictionary`.
- it is a **saved state** for savegames (`FlowGraphState`).
- the editor shows a preview or a custom editor for it.

Don't use a Resource when …
- it changes while it runs (current step, timer, position) → [RefCounted](How-To-Add-A-RefCounted) playback.
- it needs the scene tree, `_process` or a transform → [Node](How-To-Add-A-Node).
- it is shared global state for the whole game → [server](How-To-Add-A-Server).
- it is only a return value of one call → [RefCounted](How-To-Add-A-RefCounted) result.
- it is many small hot-path entries → plain C++ structs inside the class.

## Where the files go
| What | Where |
|---|---|
| Resources | [`scene/resources/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/scene/resources) |
| Resources of a server | next to it, e.g. [`servers/subtitle/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/servers/subtitle) |
| Optional feature | [`modules/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules) `<name>/` ([How to add a module](How-To-Add-A-Module)) |
| Registration | [`scene/register_scene_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/register_scene_types.cpp) |

## Step 1: Write the header
- `GDCLASS` first, then public enums, private data with defaults, `_bind_methods()`, setters and getters.
- Data only. No timer, no "current position".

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
<sub>[`scene/resources/cutscene.h`, lines 40–66](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/resources/cutscene.h#L40-L66)</sub>
<!-- /embed -->

## Step 2: Setters call `emit_changed()`
- The Inspector, previews and nodes listen to `changed`. A setter without it leaves them stale.
- A setter that changes the hints of another property also calls `notify_property_list_changed()`.

<!-- embed: scene/resources/cutscene.cpp#L42-L46 -->
```cpp
void Cutscene::set_scene_path(const String &p_path) {
    scene_path = p_path;
    emit_changed();
    notify_property_list_changed(); // The animation suggestions come from the scene.
}
```
<sub>[`scene/resources/cutscene.cpp`, lines 42–46](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/resources/cutscene.cpp#L42-L46)</sub>
<!-- /embed -->

## Step 3: Bind properties with hints
- Bind methods first ([common steps](How-To-Nodes-And-Resources#bind-methods-properties-and-enums)), then one `ADD_PROPERTY` per field.

<!-- embed: scene/resources/cutscene.cpp#L213-L218 -->
```cpp
ADD_PROPERTY(PropertyInfo(Variant::STRING_NAME, "animation"), "set_animation", "get_animation");
ADD_PROPERTY(PropertyInfo(Variant::STRING, "scene_path", PROPERTY_HINT_FILE, "*.tscn,*.scn"), "set_scene_path", "get_scene_path");
ADD_PROPERTY(PropertyInfo(Variant::STRING, "video_path", PROPERTY_HINT_FILE, "*.ogv,*.tres,*.res"), "set_video_path", "get_video_path");
ADD_PROPERTY(PropertyInfo(Variant::PACKED_STRING_ARRAY, "video_audio_locales", PROPERTY_HINT_TYPE_STRING, vformat("%d/%d:", Variant::STRING, PROPERTY_HINT_LOCALE_ID)), "set_video_audio_locales", "get_video_audio_locales");
ADD_PROPERTY(PropertyInfo(Variant::BOOL, "skippable"), "set_skippable", "is_skippable");
ADD_PROPERTY(PropertyInfo(Variant::FLOAT, "skip_hold_time", PROPERTY_HINT_RANGE, "0,10,0.05,or_greater,suffix:s"), "set_skip_hold_time", "get_skip_hold_time");
```
<sub>[`scene/resources/cutscene.cpp`, lines 213–218](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/resources/cutscene.cpp#L213-L218)</sub>
<!-- /embed -->

The hint decides the Inspector field:

| Hint | Inspector shows | Hint string (from the fork) |
|---|---|---|
| `PROPERTY_HINT_RANGE` | slider / spin box | `"0,10,0.05,or_greater,suffix:s"` |
| `PROPERTY_HINT_ENUM` | drop-down | `"Physics,Idle,Manual"` |
| `PROPERTY_HINT_FILE` / `_DIR` | path + dialog | `"*.tscn,*.scn"` |
| `PROPERTY_HINT_RESOURCE_TYPE` | resource picker | `"Cutscene"` |
| `PROPERTY_HINT_ARRAY_TYPE` | typed array | `MAKE_RESOURCE_TYPE_HINT("DialogueSpeaker")` |
| `PROPERTY_HINT_INPUT_NAME` | input action picker | `"show_builtin,loose_mode"` |

## Step 4: Hints that change
- Override `_validate_property()` when a hint depends on another value. Here the animation names come from the scene.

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
<sub>[`scene/resources/cutscene.cpp`, lines 156–172](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/resources/cutscene.cpp#L156-L172)</sub>
<!-- /embed -->

## Step 5: Decide what is stored
- Property names are the keys in `.tres`, JSON, INI and CSV. Renaming one later breaks saved files.
- `PROPERTY_USAGE_DEFAULT` = `STORAGE | EDITOR`: saved and shown. `PROPERTY_USAGE_NO_EDITOR` = `STORAGE`: saved, not shown.
- Use it for data a custom editor owns. `FlowGraph` saves its nodes and connections, but the graph editor edits them:

<!-- embed: modules/flow_graph/flow_graph.cpp#L655-L661 -->
```cpp
ADD_PROPERTY(PropertyInfo(Variant::ARRAY, "variables", PROPERTY_HINT_ARRAY_TYPE, MAKE_RESOURCE_TYPE_HINT("FlowVariable")), "set_variables", "get_variables");
ADD_PROPERTY(PropertyInfo(Variant::INT, "start_node_id"), "set_start_node_id", "get_start_node_id");
ADD_PROPERTY(PropertyInfo(Variant::PACKED_INT32_ARRAY, "node_ids", PROPERTY_HINT_NONE, "", PROPERTY_USAGE_NO_EDITOR), "_set_node_ids", "get_node_ids");
ADD_PROPERTY(PropertyInfo(Variant::ARRAY, "nodes", PROPERTY_HINT_ARRAY_TYPE, MAKE_RESOURCE_TYPE_HINT("FlowNode"), PROPERTY_USAGE_NO_EDITOR), "_set_nodes", "_get_nodes");
ADD_PROPERTY(PropertyInfo(Variant::ARRAY, "connections", PROPERTY_HINT_NONE, "", PROPERTY_USAGE_NO_EDITOR), "_set_connections", "_get_connections");
ADD_PROPERTY(PropertyInfo(Variant::ARRAY, "frames", PROPERTY_HINT_ARRAY_TYPE, MAKE_RESOURCE_TYPE_HINT("FlowFrame"), PROPERTY_USAGE_NO_EDITOR), "set_frames", "get_frames");
ADD_PROPERTY(PropertyInfo(Variant::INT, "next_node_id", PROPERTY_HINT_NONE, "", PROPERTY_USAGE_NO_EDITOR), "_set_next_node_id", "_get_next_node_id");
```
<sub>[`modules/flow_graph/flow_graph.cpp`, lines 655–661](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/modules/flow_graph/flow_graph.cpp#L655-L661)</sub>
<!-- /embed -->

- Storage-only setters may start with `_` (`_set_nodes`). They are still bound, or loading fails.

## Step 6: A collection of resources
- A list of resources is its own Resource with a typed array property. Name it in plural: `DialogueSpeakers`, not `DialogueSpeakerList`.
- Inside, keep a `Vector<Ref<T>>`; convert to `TypedArray<T>` only at the API boundary.

<!-- embed: servers/subtitle/dialogue_speaker.h#L78-L92 -->
```cpp
class DialogueSpeakers : public Resource {
    GDCLASS(DialogueSpeakers, Resource);

    Vector<Ref<DialogueSpeaker>> speakers;

    void _speaker_changed();
    void _connect_speakers(bool p_connect);

protected:
    static void _bind_methods();

public:
    void set_speakers(const TypedArray<DialogueSpeaker> &p_speakers);
    TypedArray<DialogueSpeaker> get_speakers() const;
    const Vector<Ref<DialogueSpeaker>> &get_speaker_list() const { return speakers; }
```
<sub>[`servers/subtitle/dialogue_speaker.h`, lines 78–92](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/servers/subtitle/dialogue_speaker.h#L78-L92)</sub>
<!-- /embed -->

- Forward the `changed` of each element, so an edit inside one speaker reaches the owner of the list:

<!-- embed: servers/subtitle/dialogue_speaker.cpp#L182-L192 -->
```cpp
void DialogueSpeakers::set_speakers(const TypedArray<DialogueSpeaker> &p_speakers) {
    _connect_speakers(false);
    speakers.clear();
    for (int idx = 0; idx < p_speakers.size(); idx++) {
        // The Inspector adds empty slots while an array is edited; keep them so the edit can be finished.
        const Ref<DialogueSpeaker> speaker = p_speakers[idx];
        speakers.push_back(speaker);
    }
    _connect_speakers(true);
    emit_changed();
}
```
<sub>[`servers/subtitle/dialogue_speaker.cpp`, lines 182–192](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/servers/subtitle/dialogue_speaker.cpp#L182-L192)</sub>
<!-- /embed -->

<!-- embed: servers/subtitle/dialogue_speaker.cpp#L311 -->
```cpp
ADD_PROPERTY(PropertyInfo(Variant::ARRAY, "speakers", PROPERTY_HINT_ARRAY_TYPE, MAKE_RESOURCE_TYPE_HINT("DialogueSpeaker")), "set_speakers", "get_speakers");
```
<sub>[`servers/subtitle/dialogue_speaker.cpp`, line 311](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/servers/subtitle/dialogue_speaker.cpp#L311)</sub>
<!-- /embed -->

## Step 7: Keep runtime state out
- A Resource is shared: two players using the same `Cutscene` must not see each other's progress.
- State of one run goes in a playback ([RefCounted](How-To-Add-A-RefCounted)), the link to the scene in a [Node](How-To-Add-A-Node).
- Offer `validate()` returning messages (`PackedStringArray`), so editors and tests can check the data without running it.

## Watch out
- *Inspector or preview does not update* → setter misses `emit_changed()`.
- *Property is not saved* → no setter/getter pair in `ADD_PROPERTY`, or usage without `STORAGE`.
- *Edit inside an array element is not noticed* → element `changed` not forwarded.
- *Two nodes disturb each other* → runtime state stored in the shared Resource.
- *Old `.tres` loads empty values* → a property was renamed. Keep the old name: [How to change and deprecate API](How-To-Change-And-Deprecate-API).
- Disconnect element signals in the destructor (`~DialogueSpeakers()` does it).

## From GDScript, C# or GDExtension?
- **GDScript:** `class_name MyData extends Resource`, `@export var` per property. Call `emit_changed()` in setters too.
- **C#:** `[GlobalClass] public partial class MyData : Resource`, `[Export]` properties.
- **GDExtension:** same C++ as above, includes from `godot_cpp/`.

```gdscript
class_name MyData
extends Resource

@export var skippable: bool = true:
	set(value):
		skippable = value
		emit_changed()
```

## Checklist
- [ ] It is data: edited, saved or shared. No runtime state.
- [ ] Every setter calls `emit_changed()`.
- [ ] Every property bound with a fitting hint; storage-only fields hidden.
- [ ] Property names final (they are file keys).
- [ ] Lists are a plural Resource with a typed array; element `changed` forwarded.
- [ ] `validate()` if the data can be wrong.
- [ ] [Common steps](How-To-Nodes-And-Resources#common-steps-for-every-kind) done: registered, icon, docs, test, glue.

See also: [How to add a Node](How-To-Add-A-Node), [How to add a RefCounted](How-To-Add-A-RefCounted), [How to customize the Inspector](How-To-Customize-The-Inspector), [How to add a file format](How-To-Add-A-File-Format).
