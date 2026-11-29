# How to change the Inspector of a Resource

The Inspector builds itself from the properties of an object. When that is not enough, there are three levels, from "change one line" to "write your own field". Examples: the **Cutscene** preview (#486) and the **speaker picker** of the subtitles (#483).

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Which level do I need?](#which-level-do-i-need)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Naming](#naming)<br>
5\. [Level 1: hints, groups, hiding](#level-1-hints-groups-hiding)<br>
6\. [Level 2: a preview with an Inspector plugin](#level-2-a-preview-with-an-inspector-plugin)<br>
7\. [Level 3: replace one field](#level-3-replace-one-field)<br>
8\. [Watch out](#watch-out)<br>
9\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
10\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Level 1: hints, groups, usage flags, `_validate_property()` in the class itself.
2. Level 2: an `EditorInspectorPlugin` with `parse_begin()` adds a preview control.
3. Level 3: `parse_property()` + an `EditorProperty` replace one field.
4. Add the plugin with `add_inspector_plugin()` from an `EditorPlugin`.
5. Playtest in the editor.

## Which level do I need?
| You want | Level | You write |
|---|---|---|
| slider, drop-down, file picker, unit, group, hidden property | **1** | `PropertyInfo` hints in `_bind_methods()`, maybe `_validate_property()` |
| extra info above, between or below properties | **2** | `EditorInspectorPlugin` with `parse_begin()` + a control |
| a different field for one property | **3** | `EditorInspectorPlugin` with `parse_property()` + an `EditorProperty` |

- Start at level 1. Most "I need a custom Inspector" ideas are a missing hint.

## Where the files go
| What | Where |
|---|---|
| Hints | the class itself, `_bind_methods()` ([`scene/resources/cutscene.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/resources/cutscene.cpp)) |
| Inspector plugins | [`editor/inspector/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/inspector) `<name>_editor_plugin.h` / `.cpp` |
| Custom fields (`EditorProperty`) | [`editor/inspector/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/inspector) `editor_<name>.h` / `.cpp` |
| Plugin next to a dock | the dock's plugin file ([`editor/scene/texture/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/scene/texture)) |
| Registration | `add_inspector_plugin(...)` in an `EditorPlugin` constructor |

## Naming
- Plugin `EditorInspectorPlugin<Class>`, preview `<Class>Preview`, field `EditorProperty<What>`.

## Level 1: hints, groups, hiding
- Everything happens in the class, see [How to add a new Node or Resource](How-To-Nodes-And-Resources#step-3-bind-methods-properties-and-enums).
- **Hints** choose the field:

<!-- embed: scene/resources/cutscene.cpp#L218 -->
```cpp
ADD_PROPERTY(PropertyInfo(Variant::FLOAT, "skip_hold_time", PROPERTY_HINT_RANGE, "0,10,0.05,or_greater,suffix:s"), "set_skip_hold_time", "get_skip_hold_time");
```
<sub>[`scene/resources/cutscene.cpp`, line 218](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/resources/cutscene.cpp#L218)</sub>
<!-- /embed -->

<!-- embed: scene/main/cutscene_player.cpp#L397 -->
```cpp
ADD_PROPERTY(PropertyInfo(Variant::STRING_NAME, "skip_action", PROPERTY_HINT_INPUT_NAME, "show_builtin,loose_mode"), "set_skip_action", "get_skip_action");
```
<sub>[`scene/main/cutscene_player.cpp`, line 397](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/main/cutscene_player.cpp#L397)</sub>
<!-- /embed -->

- **Groups** fold properties; the prefix is cut in the Inspector.

<!-- embed: scene/resources/camera_attributes.cpp#L129-L131 -->
```cpp
ADD_GROUP("Exposure", "exposure_");
ADD_PROPERTY(PropertyInfo(Variant::FLOAT, "exposure_sensitivity", PROPERTY_HINT_RANGE, "0.1,32000.0,0.1,suffix:ISO"), "set_exposure_sensitivity", "get_exposure_sensitivity");
ADD_PROPERTY(PropertyInfo(Variant::FLOAT, "exposure_multiplier", PROPERTY_HINT_RANGE, "0.0,8.0,0.001,or_greater"), "set_exposure_multiplier", "get_exposure_multiplier");
```
<sub>[`scene/resources/camera_attributes.cpp`, lines 129–131](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/resources/camera_attributes.cpp#L129-L131)</sub>
<!-- /embed -->

- **Hidden but saved:** `PROPERTY_USAGE_NO_EDITOR`. `STORAGE` = saved, `EDITOR` = shown, `DEFAULT` = both.

<!-- embed: scene/resources/audio/audio_stream.cpp#L559 -->
```cpp
ADD_PROPERTY(PropertyInfo(Variant::PACKED_BYTE_ARRAY, "cover_data", PROPERTY_HINT_NONE, "", PROPERTY_USAGE_NO_EDITOR), "set_cover_data", "get_cover_data");
```
<sub>[`scene/resources/audio/audio_stream.cpp`, line 559](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/resources/audio/audio_stream.cpp#L559)</sub>
<!-- /embed -->

- **Hints that change at runtime:** override `_validate_property()`. Hide a property with `p_property.usage &= ~PROPERTY_USAGE_EDITOR`.
- Call `notify_property_list_changed()` in the setter the hint depends on:

<!-- embed: scene/resources/cutscene.cpp#L42-L46 -->
```cpp
void Cutscene::set_scene_path(const String &p_path) {
    scene_path = p_path;
    emit_changed();
    notify_property_list_changed(); // The animation suggestions come from the scene.
}
```
<sub>[`scene/resources/cutscene.cpp`, lines 42–46](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/resources/cutscene.cpp#L42-L46)</sub>
<!-- /embed -->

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

## Level 2: a preview with an Inspector plugin
The Inspector asks every plugin about every object. If one says "mine", it can add controls with `add_custom_control()`.

| Method | Called | Use |
|---|---|---|
| `can_handle(object)` | once per object | "is this my class?" |
| `parse_begin(object)` | before all properties | preview, summary |
| `parse_category(object, category)` | each class header | per class level |
| `parse_group(object, group)` | each group | per group |
| `parse_property(...)` | each property | replace the field (level 3) |
| `parse_end(object)` | after all properties | warnings, stats |

- **The plugin:** two methods and a header.

<!-- embed: editor/inspector/cutscene_editor_plugin.cpp#L135-L141 -->
```cpp
bool EditorInspectorPluginCutscene::can_handle(Object *p_object) {
    return Object::cast_to<Cutscene>(p_object) != nullptr;
}

void EditorInspectorPluginCutscene::parse_begin(Object *p_object) {
    add_custom_control(memnew(CutscenePreview(Ref<Cutscene>(Object::cast_to<Cutscene>(p_object)))));
}
```
<sub>[`editor/inspector/cutscene_editor_plugin.cpp`, lines 135–141](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/inspector/cutscene_editor_plugin.cpp#L135-L141)</sub>
<!-- /embed -->

<!-- embed: editor/inspector/cutscene_editor_plugin.h#L61-L67 -->
```cpp
class EditorInspectorPluginCutscene : public EditorInspectorPlugin {
    GDCLASS(EditorInspectorPluginCutscene, EditorInspectorPlugin);

public:
    virtual bool can_handle(Object *p_object) override;
    virtual void parse_begin(Object *p_object) override;
};
```
<sub>[`editor/inspector/cutscene_editor_plugin.h`, lines 61–67](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/inspector/cutscene_editor_plugin.h#L61-L67)</sub>
<!-- /embed -->

- **The preview control** follows the resource: connect `changed` on enter, disconnect on exit. Edits then update it by themselves.

<!-- embed: editor/inspector/cutscene_editor_plugin.cpp#L105-L122 -->
```cpp
void CutscenePreview::_notification(int p_what) {
    switch (p_what) {
        case NOTIFICATION_ENTER_TREE: {
            if (cutscene.is_valid()) {
                cutscene->connect_changed(callable_mp(this, &CutscenePreview::_update));
            }
            _update();
        } break;
        case NOTIFICATION_EXIT_TREE: {
            if (cutscene.is_valid()) {
                cutscene->disconnect_changed(callable_mp(this, &CutscenePreview::_update));
            }
        } break;
        case NOTIFICATION_THEME_CHANGED: {
            _update();
        } break;
    }
}
```
<sub>[`editor/inspector/cutscene_editor_plugin.cpp`, lines 105–122](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/inspector/cutscene_editor_plugin.cpp#L105-L122)</sub>
<!-- /embed -->

- The Inspector rebuilds your control often. Keep state in the resource, not in the control.
- Cache expensive work (`CutscenePreview` keeps `cached_key`) and reload only when the input changed.
- **Register it** from an `EditorPlugin` constructor. No fitting plugin? Write a tiny one and add it with `EditorPlugins::add_by_type<...>()`.

<!-- embed: editor/inspector/subtitle_editor_plugin.cpp#L502-L504 -->
```cpp
Ref<EditorInspectorPluginCutscene> cutscene_plugin; // Cutscene preview (#486).
cutscene_plugin.instantiate();
add_inspector_plugin(cutscene_plugin);
```
<sub>[`editor/inspector/subtitle_editor_plugin.cpp`, lines 502–504](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/inspector/subtitle_editor_plugin.cpp#L502-L504)</sub>
<!-- /embed -->

## Level 3: replace one field
Example: `speaker` is a `StringName`, but we want a text box **plus** a picker button.

- **Step 1:** in `parse_property()` return `true` for the property you take over, `false` for all others.

<!-- embed: editor/inspector/dialogue_speaker_editor_plugin.cpp#L177-L183 -->
```cpp
bool EditorInspectorPluginDialogueSpeaker::parse_property(Object *p_object, const Variant::Type p_type, const String &p_path, const PropertyHint p_hint, const String &p_hint_text, const BitField<PropertyUsageFlags> p_usage, const bool p_wide) {
    if (p_type != Variant::STRING_NAME || p_path != "speaker" || !_has_speaker_id_property(p_object)) {
        return false;
    }
    add_property_editor(p_path, memnew(EditorPropertySpeakerId));
    return true;
}
```
<sub>[`editor/inspector/dialogue_speaker_editor_plugin.cpp`, lines 177–183](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/inspector/dialogue_speaker_editor_plugin.cpp#L177-L183)</sub>
<!-- /embed -->

- **Step 2:** the field is an `EditorProperty` with two directions:
  - value → field: `update_property()`, read with `get_edited_property_value()`.
  - field → value: `emit_changed(get_edited_property(), new_value)`. The Inspector adds **undo/redo**.
- Call `add_focusable(control)` for every control that can take focus.
- Header: [`editor_speaker_picker.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/inspector/editor_speaker_picker.h).

<!-- embed: editor/inspector/editor_speaker_picker.cpp#L237-L243 -->
```cpp
void EditorPropertySpeakerId::_commit() {
    const StringName id = StringName(line_edit->get_text().strip_edges());
    if (id != StringName(get_edited_property_value())) {
        emit_changed(get_edited_property(), id);
    }
}
```
<sub>[`editor/inspector/editor_speaker_picker.cpp`, lines 237–243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/inspector/editor_speaker_picker.cpp#L237-L243)</sub>
<!-- /embed -->

<!-- embed: editor/inspector/editor_speaker_picker.cpp#L263-L269 -->
```cpp
    const String id = StringName(get_edited_property_value());
    if (line_edit->get_text() != id) {
        line_edit->set_text(id);
    }
    line_edit->set_editable(!is_read_only());
    pick_button->set_disabled(is_read_only());
}
```
<sub>[`editor/inspector/editor_speaker_picker.cpp`, lines 263–269](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/inspector/editor_speaker_picker.cpp#L263-L269)</sub>
<!-- /embed -->

## Watch out
Rules of this fork:

- **The Inspector of a file is a read-only preview.** Editing happens in a dock. Buttons for actions on the file (Validate, Save POT…) are fine.
- **No "Open in … Dock" buttons** ([How to add a dock](How-To-Add-A-Dock#watch-out)).
- **One plugin per class.** For a family (CSV, INI, JSON) share a base view; no `if` chains. Model: [`editor/inspector/data_file_inspector_plugin.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/inspector/data_file_inspector_plugin.h).
- **Narrow must work:** wrap labels (`AUTOWRAP_WORD_SMART`), put button rows in an `HFlowContainer`.
- **No game logic here.** `validate()` lives in the Resource; the Inspector shows the result.

Typical errors:

- *Connect errors, crash after closing a scene* → no disconnect on `NOTIFICATION_EXIT_TREE`.
- *Undo broken* → value set directly, not via `emit_changed()`.
- *Old value after undo* → field not refreshed in `update_property()`.
- *Hint change not shown* → `notify_property_list_changed()` missing.

## From GDScript, C# or GDExtension?
Yes, all three levels.

- **Level 1:** `@export_range`, `@export_enum`, `@export_file`, `@export_group`, `@export_storage` in GDScript; `[Export(PropertyHint...)]`, `[ExportGroup]` in C#. Both can override `_validate_property()`.
- **Levels 2 and 3** need an [editor plugin](https://docs.godotengine.org/en/latest/tutorials/plugins/editor/inspector_plugins.html): extend `EditorInspectorPlugin`, then `add_inspector_plugin()` in `_enter_tree()` and `remove_inspector_plugin()` in `_exit_tree()`.
- **Own field in script:** extend `EditorProperty`, override `_update_property()`, call `emit_changed(...)`.
- **C++ (GDExtension):** same classes with `godot_cpp`; virtuals start with `_` (`_can_handle`, `_parse_begin`); register at `MODULE_INITIALIZATION_LEVEL_EDITOR`.

```gdscript
@tool
extends EditorInspectorPlugin

func _can_handle(object: Object) -> bool:
	return object is Cutscene

func _parse_begin(object: Object) -> void:
	var label := Label.new()
	label.text = "\n".join(object.validate())
	add_custom_control(label)
```

```csharp
[Tool]
public partial class CutsceneInspectorPlugin : EditorInspectorPlugin
{
    public override bool _CanHandle(GodotObject @object) => @object is Cutscene;
}
```

## Checklist
- [ ] Tried level 1 first.
- [ ] `can_handle()` checks the exact class with `Object::cast_to`.
- [ ] Preview follows `changed` and disconnects on `EXIT_TREE`; expensive work cached.
- [ ] Custom field: writes only via `emit_changed()`, reads in `update_property()`, respects `is_read_only()`.
- [ ] Plugin added with `add_inspector_plugin()` by a registered `EditorPlugin`.
- [ ] Playtest: edit properties, preview follows; Ctrl+Z works; narrow Inspector has no horizontal scroll bar; no errors in Output.

See also: [How to add a dock](How-To-Add-A-Dock), [How to add a new Node or Resource](How-To-Nodes-And-Resources).
