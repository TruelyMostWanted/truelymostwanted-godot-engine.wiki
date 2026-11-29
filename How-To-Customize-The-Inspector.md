# How to change the Inspector of a Resource

The Inspector builds itself from the properties of an object. Often that's all you need. When it isn't, there are three levels, from "change one line" to "write your own field". This page goes through them in order, with real examples from this fork: the **Cutscene** preview (#486) and the **speaker picker** of the subtitles (#483).

Code links point to a fixed commit, so the line numbers stay correct even when the files change later.

<!-- toc -->
**Contents**

1\. [Which level do I need?](#which-level-do-i-need)<br>
2\. [Where the files go](#where-the-files-go)<br>
3\. [Level 1: hints, groups and hiding](#level-1-hints-groups-and-hiding)<br>
4\. [Level 2: add a preview with an Inspector plugin](#level-2-add-a-preview-with-an-inspector-plugin)<br>
&emsp;4.1\. [The plugin](#the-plugin)<br>
&emsp;4.2\. [The preview control](#the-preview-control)<br>
&emsp;4.3\. [Register the plugin](#register-the-plugin)<br>
5\. [Level 3: replace the field of one property](#level-3-replace-the-field-of-one-property)<br>
6\. [Our rules for the Inspector](#our-rules-for-the-inspector)<br>
7\. [Can I do this from GDScript, C# or GDExtension?](#can-i-do-this-from-gdscript-c-or-gdextension)<br>
8\. [Checklist and common mistakes](#checklist-and-common-mistakes)
<!-- /toc -->

## Which level do I need?

| You want ... | Level | What you write |
|---|---|---|
| a slider, a drop-down, a file picker, a unit (`s`, `px`), groups, a hidden property | **1** | only `PropertyInfo` hints in `_bind_methods()`, maybe `_validate_property()` |
| extra information above, between or below the properties (a preview, a summary, warnings) | **2** | an `EditorInspectorPlugin` with `parse_begin()` + a control |
| a completely different field for one property (a picker, a custom widget) | **3** | an `EditorInspectorPlugin` with `parse_property()` + an `EditorProperty` |

Always start at level 1. Most "I need a custom Inspector" ideas turn out to be a missing hint.

## Where the files go

| What | Folder | Example |
|---|---|---|
| Hints | in the class itself, `_bind_methods()` | `scene/resources/cutscene.cpp` |
| Inspector plugins of the fork | `editor/inspector/<name>_editor_plugin.h` / `.cpp` | `editor/inspector/cutscene_editor_plugin.*` |
| Custom property fields (`EditorProperty`) | `editor/inspector/editor_<name>.h` / `.cpp` | `editor/inspector/editor_speaker_picker.*` |
| Inspector plugin next to a dock | same file as the dock's plugin | `editor/scene/texture/sprite_sheet_editor_plugin.*` |
| Registration | constructor of an `EditorPlugin`: `add_inspector_plugin(...)` | `editor/inspector/subtitle_editor_plugin.cpp` |

Naming: the plugin is `EditorInspectorPlugin<Class>` (`EditorInspectorPluginCutscene`), a preview control `<Class>Preview` (`CutscenePreview`), a field `EditorProperty<What>` (`EditorPropertySpeakerId`).

## Level 1: hints, groups and hiding

Everything here happens in the class itself, see [How to add a new Node or Resource](How-To-Nodes-And-Resources#bind-methods-properties-and-enums).

**Hints** choose the field:

```cpp
ADD_PROPERTY(PropertyInfo(Variant::FLOAT, "skip_hold_time", PROPERTY_HINT_RANGE, "0,10,0.05,or_greater,suffix:s"), "set_skip_hold_time", "get_skip_hold_time");
ADD_PROPERTY(PropertyInfo(Variant::STRING_NAME, "skip_action", PROPERTY_HINT_INPUT_NAME, "show_builtin,loose_mode"), "set_skip_action", "get_skip_action");
ADD_PROPERTY(PropertyInfo(Variant::STRING, "scene_path", PROPERTY_HINT_FILE, "*.tscn,*.scn"), "set_scene_path", "get_scene_path");
```

**Groups** fold properties together. Everything after `ADD_GROUP` until the next group belongs to it; the prefix is cut off in the Inspector (made-up example):

```cpp
ADD_GROUP("Skip", "skip_");
ADD_PROPERTY(PropertyInfo(Variant::BOOL, "skip_enabled"), "set_skip_enabled", "is_skip_enabled"); // Shown as "Enabled" under "Skip".
ADD_PROPERTY(PropertyInfo(Variant::FLOAT, "skip_hold_time"), "set_skip_hold_time", "get_skip_hold_time");
```

**Hidden but saved**: use the usage flags. `PROPERTY_USAGE_STORAGE` = saved in the file, `PROPERTY_USAGE_EDITOR` = shown in the Inspector, `PROPERTY_USAGE_DEFAULT` = both, `PROPERTY_USAGE_NO_EDITOR` = saved but not shown. The cover image bytes of an `AudioStream` are stored like this ([`audio_stream.cpp`, line 559](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/resources/audio/audio_stream.cpp#L559)):

```cpp
ADD_PROPERTY(PropertyInfo(Variant::PACKED_BYTE_ARRAY, "cover_data", PROPERTY_HINT_NONE, "", PROPERTY_USAGE_NO_EDITOR), "set_cover_data", "get_cover_data");
```

**Hints that change at runtime**: override `_validate_property()`. The Inspector calls it every time it redraws. `Cutscene` turns the `animation` field into a text field with suggestions taken from the chosen scene, [`cutscene.cpp` (lines 156–172)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/resources/cutscene.cpp#L156-L172):

```cpp
void Cutscene::_validate_property(PropertyInfo &p_property) const {
	if (p_property.name != "animation") {
		return;
	}
	p_property.hint = PROPERTY_HINT_ENUM_SUGGESTION;
	if (Engine::get_singleton()->is_editor_hint() && !scene_path.is_empty()) {
		// ... read the animation names of the scene ...
		p_property.hint_string = String(",").join(names);
	}
}
```

You can also hide a property depending on another one: `p_property.usage &= ~PROPERTY_USAGE_EDITOR;`. In the setter of the property it depends on, call `notify_property_list_changed()` so the Inspector asks again. `Cutscene::set_scene_path()` does exactly that ([line 45](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/resources/cutscene.cpp#L45)).

## Level 2: add a preview with an Inspector plugin

An `EditorInspectorPlugin` is asked for every object the Inspector shows. If it says "mine", it can add controls at fixed points while the Inspector is built:

| Method | Called ... | Typical use |
|---|---|---|
| `can_handle(object)` | once per object | "is this my class?" |
| `parse_begin(object)` | before all properties | a preview, a summary |
| `parse_category(object, category)` | at each class header (e.g. "Cutscene", "Resource") | something per class level |
| `parse_group(object, group)` | at each group | something per group |
| `parse_property(...)` | for each property | replace the field (level 3) |
| `parse_end(object)` | after all properties | warnings, statistics |

You add your control with `add_custom_control(control)`.

### The plugin

The Cutscene plugin is just two methods, [`cutscene_editor_plugin.cpp` (lines 135–141)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/inspector/cutscene_editor_plugin.cpp#L135-L141):

```cpp
bool EditorInspectorPluginCutscene::can_handle(Object *p_object) {
	return Object::cast_to<Cutscene>(p_object) != nullptr;
}

void EditorInspectorPluginCutscene::parse_begin(Object *p_object) {
	add_custom_control(memnew(CutscenePreview(Ref<Cutscene>(Object::cast_to<Cutscene>(p_object)))));
}
```

Header, [`cutscene_editor_plugin.h` (lines 61–67)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/inspector/cutscene_editor_plugin.h#L61-L67):

```cpp
class EditorInspectorPluginCutscene : public EditorInspectorPlugin {
	GDCLASS(EditorInspectorPluginCutscene, EditorInspectorPlugin);

public:
	virtual bool can_handle(Object *p_object) override;
	virtual void parse_begin(Object *p_object) override;
};
```

### The preview control

The preview is a normal control. The important part: it **follows the resource**. It connects to `changed` when it enters the tree and disconnects when it leaves. So when the user edits a property, the preview updates by itself. See [`cutscene_editor_plugin.cpp` (lines 105–133)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/inspector/cutscene_editor_plugin.cpp#L105-L133):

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

CutscenePreview::CutscenePreview(const Ref<Cutscene> &p_cutscene) {
	cutscene = p_cutscene;
	details = memnew(Label);
	details->set_autowrap_mode(TextServer::AUTOWRAP_WORD_SMART); // Wraps, so a narrow Inspector needs no scroll bar.
	add_child(details);
	// ...
}
```

The Inspector throws your control away and builds a new one every time it is rebuilt (another object selected, property list changed). So don't keep state in it that must survive; keep it in the resource.

If loading something is expensive (the Cutscene preview loads a scene to know its length), **cache** it and only reload when the input changed. `CutscenePreview` keeps `cached_key` for that.

### Register the plugin

An Inspector plugin is added by an `EditorPlugin`, in its constructor. Either by the plugin of your dock (if you have one), or by a plugin that groups several Inspector plugins of a feature. The Cutscene preview is added by the subtitles plugin, [`subtitle_editor_plugin.cpp` (lines 502–504)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/inspector/subtitle_editor_plugin.cpp#L502-L504):

```cpp
Ref<EditorInspectorPluginCutscene> cutscene_plugin; // Cutscene preview (#486).
cutscene_plugin.instantiate();
add_inspector_plugin(cutscene_plugin);
```

If there is no fitting plugin yet, write a tiny `EditorPlugin` whose constructor only does this, and register it in `editor/register_editor_types.cpp` with `EditorPlugins::add_by_type<...>()`.

## Level 3: replace the field of one property

Sometimes the standard field is wrong for a property. Example: the `speaker` of a subtitle line is a `StringName`, so the Inspector would show a plain text box. We want a text box **plus** a button that opens a list of all known speakers.

**Step 1 – the plugin claims the property.** In `parse_property()`, return `true` for the property you take over, and add your field. Return `false` for all others, so they get the normal field. See [`dialogue_speaker_editor_plugin.cpp` (lines 177–183)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/inspector/dialogue_speaker_editor_plugin.cpp#L177-L183):

```cpp
bool EditorInspectorPluginDialogueSpeaker::parse_property(Object *p_object, const Variant::Type p_type, const String &p_path, const PropertyHint p_hint, const String &p_hint_text, const BitField<PropertyUsageFlags> p_usage, const bool p_wide) {
	if (p_type != Variant::STRING_NAME || p_path != "speaker" || !_has_speaker_id_property(p_object)) {
		return false; // Not mine: the Inspector shows its normal field.
	}
	add_property_editor(p_path, memnew(EditorPropertySpeakerId));
	return true; // Mine: the normal field is not added.
}
```

**Step 2 – the field: an `EditorProperty`.** It needs two directions:

- **value → field**: `update_property()` is called by the Inspector whenever the value may have changed. Read it with `get_edited_property_value()`.
- **field → value**: when the user changes something, call `emit_changed(get_edited_property(), new_value)`. The Inspector does the rest, **including undo/redo**.

See [`editor_speaker_picker.cpp` (lines 237–269)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/inspector/editor_speaker_picker.cpp#L237-L269):

```cpp
void EditorPropertySpeakerId::_commit() {
	const StringName id = StringName(line_edit->get_text().strip_edges());
	if (id != StringName(get_edited_property_value())) {
		emit_changed(get_edited_property(), id); // Field -> value (with undo/redo).
	}
}

void EditorPropertySpeakerId::update_property() {
	const String id = StringName(get_edited_property_value()); // Value -> field.
	if (line_edit->get_text() != id) {
		line_edit->set_text(id);
	}
	line_edit->set_editable(!is_read_only());
	pick_button->set_disabled(is_read_only());
}
```

And in the constructor, call `add_focusable(line_edit)` for every control that can get the keyboard focus, so the Inspector knows which property is being edited. The header is at [`editor_speaker_picker.h` (lines 80–99)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/inspector/editor_speaker_picker.h#L80-L99).

## Our rules for the Inspector

- **The Inspector of a file is a read-only preview.** Editing happens in a dock or the Script editor. Buttons for actions *on the file* (Validate, Save POT…) are fine.
- **No "Open in … Dock" buttons.** The dock opens by itself when the object is selected ([How to add a dock](How-To-Add-A-Dock#our-rules-for-docks)).
- **One Inspector plugin per class.** For a family of classes (CSV, INI, JSON, …), share a base view and let each class derive its own; no plugin with `if` chains over the classes. Model: [`editor/inspector/data_file_inspector_plugin.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/inspector/data_file_inspector_plugin.h).
- **Narrow must work.** Labels wrap (`AUTOWRAP_WORD_SMART`), rows of buttons go into an `HFlowContainer`, so the Inspector never needs a horizontal scroll bar.
- **No logic the game needs.** A check like `validate()` belongs in the Resource (so games and tests can call it); the Inspector only shows its result.

## Can I do this from GDScript, C# or GDExtension?

Yes, all three levels.

**Level 1** works with export annotations in GDScript (`@export_range`, `@export_enum`, `@export_file`, `@export_group`, `@export_storage`) and with `[Export(PropertyHint...)]` / `[ExportGroup]` in C#. `_validate_property()` can be overridden in both.

**Level 2 and 3** need an [editor plugin](https://docs.godotengine.org/en/latest/tutorials/plugins/editor/inspector_plugins.html) in your project:

**GDScript**
```gdscript
@tool
extends EditorInspectorPlugin

func _can_handle(object: Object) -> bool:
	return object is Cutscene

func _parse_begin(object: Object) -> void:
	var label := Label.new()
	label.autowrap_mode = TextServer.AUTOWRAP_WORD_SMART
	label.text = "\n".join(object.validate())
	add_custom_control(label)

func _parse_property(object: Object, type: Variant.Type, name: String, hint: PropertyHint, hint_string: String, usage: int, wide: bool) -> bool:
	if name == "animation":
		add_property_editor(name, MyAnimationProperty.new())
		return true
	return false
```

Register it from your `EditorPlugin`: `add_inspector_plugin(plugin)` in `_enter_tree()`, `remove_inspector_plugin(plugin)` in `_exit_tree()`.

**C#**
```csharp
#if TOOLS
using Godot;

[Tool]
public partial class CutsceneInspectorPlugin : EditorInspectorPlugin
{
    public override bool _CanHandle(GodotObject @object)
    {
        return @object is Cutscene;
    }

    public override void _ParseBegin(GodotObject @object)
    {
        var label = new Label();
        label.AutowrapMode = TextServer.AutowrapMode.WordSmart;
        label.Text = string.Join("\n", ((Cutscene)@object).Validate());
        AddCustomControl(label);
    }
}
#endif
```

Your own field in script: extend `EditorProperty`, override `_update_property()`, and call `emit_changed(get_edited_property(), value)` – exactly the same two directions as in C++.

**C++ (GDExtension)**: the same classes with `godot_cpp` (`EditorInspectorPlugin` with `_can_handle`, `_parse_begin`, …; note the leading underscore of the virtuals), registered at `MODULE_INITIALIZATION_LEVEL_EDITOR`, and added by your `EditorPlugin` with `add_inspector_plugin()`.

## Checklist and common mistakes

- [ ] Tried level 1 first (hints, groups, usage flags, `_validate_property`).
- [ ] `can_handle()` checks the exact class with `Object::cast_to`.
- [ ] The preview follows `changed` and disconnects on `EXIT_TREE`.
- [ ] Expensive work is cached.
- [ ] A custom field writes only through `emit_changed()`, reads only in `update_property()`, and respects `is_read_only()`.
- [ ] Plugin added with `add_inspector_plugin()` by a registered `EditorPlugin`.
- [ ] Editor playtest: select the resource, edit properties, the preview follows; Ctrl+Z works; narrow Inspector has no horizontal scroll bar; no errors in the Output.

Typical errors:

- *Errors about connecting twice / crash after closing a scene* → connected to `changed` without disconnecting in `NOTIFICATION_EXIT_TREE`.
- *Undo doesn't work for my field* → the value was set directly on the object instead of through `emit_changed()`.
- *The field shows the old value after undo* → the field is not updated in `update_property()`.
- *My hint changes don't appear* → `notify_property_list_changed()` missing in the setter it depends on.

See also: [How to add a dock](How-To-Add-A-Dock), [How to add a new Node or Resource](How-To-Nodes-And-Resources).
