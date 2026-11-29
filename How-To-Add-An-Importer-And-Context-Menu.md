# How to add an importer and a context menu entry

Two small editor extensions that often come together for a new kind of file:

- **Part A, importer:** turns a source file (`.wav`, `.png`, `.csv`) into a resource the game loads, with options in the **Import** dock.
- **Part B, context menu entry:** an extra item in a right-click menu, like "Open in Data Tables Dock".

Models: the **WAV importer** with the fork's `info/` options (#363), the **CSV Dataset** importer (#393), the **Data Tables** context menu (#420, #456).

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Importer, loader or context menu?](#importer-loader-or-context-menu)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Naming](#naming)<br>
5\. [Part A, Step 1: How importing works](#part-a-step-1-how-importing-works)<br>
6\. [Part A, Step 2: Describe the importer](#part-a-step-2-describe-the-importer)<br>
7\. [Part A, Step 3: Import options](#part-a-step-3-import-options)<br>
8\. [Part A, Step 4: Do the import](#part-a-step-4-do-the-import)<br>
9\. [Part A, Step 5: Register the importer](#part-a-step-5-register-the-importer)<br>
10\. [Part B, Step 1: Pick the slot](#part-b-step-1-pick-the-slot)<br>
11\. [Part B, Step 2: Add the items](#part-b-step-2-add-the-items)<br>
12\. [Part B, Step 3: Handle the click](#part-b-step-3-handle-the-click)<br>
13\. [Part B, Step 4: Register the plugin](#part-b-step-4-register-the-plugin)<br>
14\. [Watch out](#watch-out)<br>
15\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
16\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Importer: subclass `ResourceImporter`, answer the "describe" methods.
2. List options in `get_import_options()`; hide some in `get_option_visibility()`.
3. `import()` reads the source and saves to `p_save_path + "." + extension`.
4. Register with `ResourceFormatImporter::add_importer()`.
5. Context menu: subclass `EditorContextMenuPlugin`, add items in `get_options()`.
6. Register with `add_context_menu_plugin(slot, plugin)` from an `EditorPlugin`.

## Importer, loader or context menu?
| You want | Use |
|---|---|
| convert **once in the editor** into a fast format; the game never reads the source | **importer** (`ResourceImporter`) |
| read the file **as it is**, also at runtime from `user://` (JSON, CSV, save game) | **loader** (`ResourceFormatLoader`), [How to add a file format](How-To-Add-A-File-Format) |
| an action started by right-click | **context menu plugin** (`EditorContextMenuPlugin`) |

- Many of our formats have both: the loader runs at runtime, the importer reuses it and adds options.

## Where the files go
| What | Where |
|---|---|
| Importers | [`editor/import/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/import) `resource_importer_<name>.h` / `.cpp` |
| Importer of a module | [`modules/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules) `<name>/editor/` |
| Options shared by importers | next to the runtime class: [`scene/resources/audio/audio_stream_tags.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/resources/audio/audio_stream_tags.cpp) |
| Importer registration | `EditorNode::EditorNode()` in [`editor/editor_node.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/editor_node.cpp), or the module's `register_types.cpp` |
| Context menu plugin | the file of its dock, e.g. [`editor/data/data_tables_editor.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/data/data_tables_editor.cpp) |
| Context menu registration | constructor of the `EditorPlugin` |

- All of it is editor-only code. It never ends up in an exported game.

## Naming
- Class `ResourceImporter<Format>` (`ResourceImporterWAV`), file `resource_importer_<format>.*`.
- Importer **name**: short, lower case, stable (`"wav"`, `"csv_dataset"`). It is written into every `.import` file. **Never rename it.**
- Options `group/name` in `snake_case` (`force/mono`, `info/title`). The part before `/` becomes a group in the Import dock.
- Context menu plugin `EditorContextMenuPlugin<Thing>`.

## Part A, Step 1: How importing works
- The editor picks an importer by extension and calls `import()`. The result goes to `.godot/imported/`; a small `.import` file sits next to the source.
- `[params]` holds the options of the Import dock. Commit the `.import` files, not `.godot/`.

```ini
[remap]
importer="wav"
type="AudioStreamWAV"

[params]
force/mono=false
```

## Part A, Step 2: Describe the importer
- Five answers: name, visible name, extensions, save extension, resource type.

<!-- embed: editor/import/resource_importer_wav.cpp#L37-L55 -->
```cpp
String ResourceImporterWAV::get_importer_name() const {
    return "wav";
}

String ResourceImporterWAV::get_visible_name() const {
    return "Microsoft WAV";
}

void ResourceImporterWAV::get_recognized_extensions(List<String> *p_extensions) const {
    p_extensions->push_back("wav");
}

String ResourceImporterWAV::get_save_extension() const {
    return "sample";
}

String ResourceImporterWAV::get_resource_type() const {
    return "AudioStreamWAV";
}
```
<sub>[`editor/import/resource_importer_wav.cpp`, lines 37–55](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/import/resource_importer_wav.cpp#L37-L55)</sub>
<!-- /embed -->

| Method | What for |
|---|---|
| `get_preset_count()` / `get_preset_name()` | presets in the dock; `0` = none |
| `get_priority_for_file(path)` | two importers, one extension: higher wins |
| `can_import_threaded()` | `true` if `import()` is safe on a worker thread |
| `get_format_version()` | raise it when the output changes: all files reimport |

- The **CSV Dataset** importer shows priorities. It beats the translation importer for data files, loses for translation files. It saves nothing (empty save extension), so the CSV loader reads the file as is.

<!-- embed: editor/import/resource_importer_csv_dataset.cpp#L52-L55 -->
```cpp
float ResourceImporterCSVDataset::get_priority_for_file(const String &p_path) const {
    // Above CSV Translation (1.0) for data files, below it for translation files.
    return is_translation_file(p_path) ? 0.5 : 2.0;
}
```
<sub>[`editor/import/resource_importer_csv_dataset.cpp`, lines 52–55](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/import/resource_importer_csv_dataset.cpp#L52-L55)</sub>
<!-- /embed -->

## Part A, Step 3: Import options
- `get_import_options()` uses the `PropertyInfo` hints from [How to add a new Node or Resource](How-To-Nodes-And-Resources#step-3-bind-methods-properties-and-enums).

<!-- embed: editor/import/resource_importer_wav.cpp#L78-L92 -->
```cpp
void ResourceImporterWAV::get_import_options(const String &p_path, List<ImportOption> *r_options, int p_preset) const {
    r_options->push_back(ImportOption(PropertyInfo(Variant::BOOL, "force/8_bit"), false));
    r_options->push_back(ImportOption(PropertyInfo(Variant::BOOL, "force/mono"), false));
    r_options->push_back(ImportOption(PropertyInfo(Variant::BOOL, "force/max_rate", PROPERTY_HINT_NONE, "", PROPERTY_USAGE_DEFAULT | PROPERTY_USAGE_UPDATE_ALL_IF_MODIFIED), false));
    r_options->push_back(ImportOption(PropertyInfo(Variant::FLOAT, "force/max_rate_hz", PROPERTY_HINT_RANGE, "11025,192000,1,exp"), 44100));
    r_options->push_back(ImportOption(PropertyInfo(Variant::BOOL, "edit/trim"), false));
    r_options->push_back(ImportOption(PropertyInfo(Variant::BOOL, "edit/normalize"), false));
    // Keep the `edit/loop_mode` enum in sync with AudioStreamWAV::LoopMode (note: +1 offset due to "Detect From WAV").
    r_options->push_back(ImportOption(PropertyInfo(Variant::INT, "edit/loop_mode", PROPERTY_HINT_ENUM, "Detect From WAV,Disabled,Forward,Ping-Pong,Backward", PROPERTY_USAGE_DEFAULT | PROPERTY_USAGE_UPDATE_ALL_IF_MODIFIED), 0));
    r_options->push_back(ImportOption(PropertyInfo(Variant::INT, "edit/loop_begin"), 0));
    r_options->push_back(ImportOption(PropertyInfo(Variant::INT, "edit/loop_end"), -1));
    // Quite OK Audio is lightweight enough and supports virtually every significant AudioStreamWAV feature.
    r_options->push_back(ImportOption(PropertyInfo(Variant::INT, "compress/mode", PROPERTY_HINT_ENUM, "PCM (Uncompressed),IMA ADPCM,Quite OK Audio"), 2));
    AudioStreamTags::get_import_options(r_options);
}
```
<sub>[`editor/import/resource_importer_wav.cpp`, lines 78–92](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/import/resource_importer_wav.cpp#L78-L92)</sub>
<!-- /embed -->

- Options for **several importers** go in one function next to the runtime class. All audio importers (WAV, MP3, Ogg, Opus) share the `info/` group like this:

<!-- embed: scene/resources/audio/audio_stream_tags.cpp#L792-L800 -->
```cpp
void AudioStreamTags::get_import_options(List<ResourceImporter::ImportOption> *r_options) {
    r_options->push_back(ResourceImporter::ImportOption(PropertyInfo(Variant::BOOL, "info/read_file_tags"), true));
    for (int i = 0; i < int(sizeof(info_fields) / sizeof(info_fields[0])); i++) {
        const bool is_number = i >= 4 && i <= 8;
        r_options->push_back(ResourceImporter::ImportOption(PropertyInfo(is_number ? Variant::INT : Variant::STRING, String("info/") + info_fields[i]), is_number ? Variant(0) : Variant(String())));
    }
    r_options->push_back(ResourceImporter::ImportOption(PropertyInfo(Variant::STRING, "info/cover", PROPERTY_HINT_FILE, COVER_PATH_HINT), String()));
    r_options->push_back(ResourceImporter::ImportOption(PropertyInfo(Variant::STRING, "subtitle_path", PROPERTY_HINT_FILE, SUBTITLE_PATH_HINT), String()));
}
```
<sub>[`scene/resources/audio/audio_stream_tags.cpp`, lines 792–800](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/scene/resources/audio/audio_stream_tags.cpp#L792-L800)</sub>
<!-- /embed -->

- The default is what every existing file gets. Adding an option is safe; **renaming or removing** one loses the user's value.
- `get_option_visibility()` hides options that make no sense now. The option that controls it needs `PROPERTY_USAGE_UPDATE_ALL_IF_MODIFIED` (see `force/max_rate` above).

<!-- embed: editor/import/resource_importer_wav.cpp#L57-L62 -->
```cpp
bool ResourceImporterWAV::get_option_visibility(const String &p_path, const String &p_option, const HashMap<StringName, Variant> &p_options) const {
    if (p_option == "force/max_rate_hz" && !bool(p_options["force/max_rate"])) {
        return false;
    }

    // Don't show begin/end loop points if loop mode is auto-detected or disabled.
```
<sub>[`editor/import/resource_importer_wav.cpp`, lines 57–62](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/import/resource_importer_wav.cpp#L57-L62)</sub>
<!-- /embed -->

## Part A, Step 4: Do the import
- `import()` reads `p_source_file`, applies the options, saves to **`p_save_path + "." + get_save_extension()`**.

<!-- embed: editor/import/resource_importer_wav.cpp#L94-L106 -->
```cpp
Error ResourceImporterWAV::import(ResourceUID::ID p_source_id, const String &p_source_file, const String &p_save_path, const HashMap<StringName, Variant> &p_options, List<String> *r_platform_variants, List<String> *r_gen_files, Variant *r_metadata) {
    Dictionary options;
    for (const KeyValue<StringName, Variant> &pair : p_options) {
        options[pair.key] = pair.value;
    }

    Ref<AudioStreamWAV> sample = AudioStreamWAV::load_from_file(p_source_file, options);
    if (sample.is_valid()) {
        AudioStreamTags::apply_import_options(sample.ptr(), p_source_file, p_options);
    }
    ResourceSaver::save(sample, p_save_path + ".sample");
    return OK;
}
```
<sub>[`editor/import/resource_importer_wav.cpp`, lines 94–106](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/import/resource_importer_wav.cpp#L94-L106)</sub>
<!-- /embed -->

- **Reuse runtime code.** The importer calls `AudioStreamWAV::load_from_file()`, the same function games use.
- Return a real error (`ERR_FILE_CORRUPT`, `ERR_PARSE_ERROR`) for a broken file. Never crash, never save half a resource. For new code also check `sample.is_valid()` and the result of `ResourceSaver::save()`; the snippet above returns `OK` regardless.
- Extra files you create go into `r_gen_files`.

## Part A, Step 5: Register the importer
- Engine importers register in `EditorNode::EditorNode()`. Mark fork lines with a comment.
- In a module: `register_types.cpp` at `MODULE_INITIALIZATION_LEVEL_EDITOR`, inside `#ifdef TOOLS_ENABLED`.

<!-- embed: editor/editor_node.cpp#L8837-L8840 -->
```cpp
// Truely: data CSVs (#393).
Ref<ResourceImporterCSVDataset> import_csv_dataset;
import_csv_dataset.instantiate();
ResourceFormatImporter::get_singleton()->add_importer(import_csv_dataset);
```
<sub>[`editor/editor_node.cpp`, lines 8837–8840](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/editor_node.cpp#L8837-L8840)</sub>
<!-- /embed -->

- Files reimport when: the user clicks **Reimport**, the source changes, `get_format_version()` is raised, or the `.import` / imported file is missing (fresh clone).
- Changed what `import()` produces? Raise `get_format_version()`, or old projects keep the old result.

## Part B, Step 1: Pick the slot
One plugin object = one slot. Each slot passes a dictionary with what was clicked.

| Slot | Menu | Data keys |
|---|---|---|
| `CONTEXT_SLOT_FILESYSTEM` | files in the FileSystem dock | `selected_files` |
| `CONTEXT_SLOT_FILESYSTEM_CREATE` | FileSystem "Create…" | `base_directory`, `needs_prefix` |
| `CONTEXT_SLOT_SCENE_TREE` | Scene dock | `selected_nodes` |
| `CONTEXT_SLOT_SCENE_TABS` | scene tab | `selected_scene` |
| `CONTEXT_SLOT_SCRIPT_EDITOR` | script/shader tabs | `selected_resource`, `path` |
| `CONTEXT_SLOT_SCRIPT_EDITOR_CODE` | code editor | `code_edit`, `file_path` |
| `CONTEXT_SLOT_2D_EDITOR` | 2D viewport | `hovered_nodes`, `mouse_position` |
| `CONTEXT_SLOT_INSPECTOR_PROPERTY` | Inspector property | `property`, `object` |

<!-- embed: editor/inspector/editor_context_menu_plugin.h#L55-L64 -->
```cpp
enum ContextMenuSlot {
    CONTEXT_SLOT_SCENE_TREE,
    CONTEXT_SLOT_FILESYSTEM,
    CONTEXT_SLOT_SCRIPT_EDITOR,
    CONTEXT_SLOT_FILESYSTEM_CREATE,
    CONTEXT_SLOT_SCRIPT_EDITOR_CODE,
    CONTEXT_SLOT_SCENE_TABS,
    CONTEXT_SLOT_2D_EDITOR,
    CONTEXT_SLOT_INSPECTOR_PROPERTY,
};
```
<sub>[`editor/inspector/editor_context_menu_plugin.h`, lines 55–64](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/inspector/editor_context_menu_plugin.h#L55-L64)</sub>
<!-- /embed -->

## Part B, Step 2: Add the items
- On every menu open the editor calls `get_options(data)` (scripts: `_get_menu_options`). Look at the data, call `add_context_menu_item(name, callable, icon)`.
- Keep it **fast**: it runs on every right-click. Decide by `ResourceLoader::get_resource_type()`, never by loading the file.

<!-- embed: editor/data/data_tables_editor.cpp#L1342-L1357 -->
```cpp
void EditorContextMenuPluginDataTables::get_options(const OptionsData &p_data) {
    EditorContextMenuPlugin::get_options(p_data);
    const PackedStringArray selected = p_data.get("selected_files", PackedStringArray());
    if (selected.size() != 1) {
        return;
    }
    // By the type the file loads as, without loading it (a large file opens only when the item is used).
    const String type = ResourceLoader::get_resource_type(selected[0]);
    if (type != "JSON" && !ClassDB::is_parent_class(type, "TextDataFormat")) {
        return;
    }
    Control *gui_base = EditorNode::get_singleton()->get_gui_base();
    add_context_menu_item(TTR("Open as Text"), callable_mp(this, &EditorContextMenuPluginDataTables::_open_text), gui_base->get_editor_theme_icon(SNAME("TextFile")));
    add_context_menu_item(TTR("Open in Data Tables Dock"), callable_mp(this, &EditorContextMenuPluginDataTables::_open_data_tables), gui_base->get_editor_theme_icon(SNAME("Grid")));
    add_context_menu_item(TTR("Open in Data Tree Dock"), callable_mp(this, &EditorContextMenuPluginDataTables::_open_data_tree), gui_base->get_editor_theme_icon(SNAME("Tree")));
}
```
<sub>[`editor/data/data_tables_editor.cpp`, lines 1342–1357](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/data/data_tables_editor.cpp#L1342-L1357)</sub>
<!-- /embed -->

<!-- embed: editor/data/data_tables_editor.h#L224-L234 -->
```cpp
class EditorContextMenuPluginDataTables : public EditorContextMenuPlugin {
    GDCLASS(EditorContextMenuPluginDataTables, EditorContextMenuPlugin);

    void _open_text(const Dictionary &p_data);
    void _open_data_tables(const Dictionary &p_data);
    void _open_data_tree(const Dictionary &p_data);

public:
    using EditorContextMenuPlugin::get_options;
    virtual void get_options(const OptionsData &p_data) override;
};
```
<sub>[`editor/data/data_tables_editor.h`, lines 224–234](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/data/data_tables_editor.h#L224-L234)</sub>
<!-- /embed -->

## Part B, Step 3: Handle the click
- The callable gets the **same dictionary**. Load, act, and tell the user if it fails (a toast, no silent no-op).
- Changes to a resource or scene go through `EditorUndoRedoManager` ([How to add a dock](How-To-Add-A-Dock#step-4-undo-and-redo)).

<!-- embed: editor/data/data_tables_editor.cpp#L1329-L1340 -->
```cpp
void EditorContextMenuPluginDataTables::_open_data_tree(const Dictionary &p_data) {
    const PackedStringArray selected = p_data.get("selected_files", PackedStringArray());
    ERR_FAIL_COND(selected.size() != 1);
    const Ref<Resource> resource = ResourceLoader::load(selected[0]);
    DataTreeEditor *data_tree_editor = DataTreeEditor::get_singleton();
    if (data_tree_editor && DataTreeEditor::can_edit(resource.ptr())) {
        data_tree_editor->edit(resource);
        data_tree_editor->make_visible();
        return;
    }
    EditorToaster::get_singleton()->popup_str(vformat(TTR("\"%s\" has no data tree (a CSV needs the header Path,Key,Value)."), selected[0].get_file()), EditorToaster::SEVERITY_WARNING);
}
```
<sub>[`editor/data/data_tables_editor.cpp`, lines 1329–1340](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/data/data_tables_editor.cpp#L1329-L1340)</sub>
<!-- /embed -->

## Part B, Step 4: Register the plugin
- The feature's `EditorPlugin` creates it and adds it to its slot. Two menus = two plugins.

<!-- embed: editor/data/data_tables_editor.cpp#L1377-L1385 -->
```cpp
DataTablesEditorPlugin::DataTablesEditorPlugin() {
    data_tables_editor = memnew(DataTablesEditor);
    data_tables_editor->set_custom_minimum_size(Size2(0, 250) * EDSCALE);
    EditorDockManager::get_singleton()->add_dock(data_tables_editor);
    data_tables_editor->close();

    context_menu_plugin.instantiate();
    add_context_menu_plugin(EditorContextMenuPlugin::CONTEXT_SLOT_FILESYSTEM, context_menu_plugin);
}
```
<sub>[`editor/data/data_tables_editor.cpp`, lines 1377–1385](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/8cfa3e77853383555ebe0c87d0430d2ca1f08a83/editor/data/data_tables_editor.cpp#L1377-L1385)</sub>
<!-- /embed -->

## Watch out
- **"Open in …" lives in the context menu**, never as a button in the Inspector or a dock. The dock also opens by itself on selection; the menu is the manual way.
- **Name the target:** "Open in Data Tables Dock", not "Open".
- **Importer and option names are forever.** Changing them breaks `.import` files of every project.
- **Same code at runtime and in the importer.** The importer only adds editor options.
- **Web export:** imported files land in the PCK. Pick a small, quick-to-load output.
- *Importer not used* → another importer has higher priority, or an old `.import` names another `importer=` (pick **Import As**, Reimport).
- *Options changed, file did not* → no Reimport, or `import()` ignores the option.
- *Game loads nothing* → `import()` saved to a path without the save extension.
- *Right-click menu is slow* → files loaded in `get_options()`.

## From GDScript, C# or GDExtension?
Yes, both. Importers are `EditorImportPlugin` (`add_import_plugin()`), menus are `EditorContextMenuPlugin` (`add_context_menu_plugin()`), from an [editor plugin](https://docs.godotengine.org/en/latest/tutorials/plugins/editor/import_plugins.html).

- **GDScript / C#:** override the `_`-prefixed virtuals (`_get_importer_name`, `_import`, `_get_menu_options`; PascalCase in C#). C# classes are `[Tool]` and `partial`.
- **C++ (GDExtension):** subclass the same classes from `godot_cpp`, register at `MODULE_INITIALIZATION_LEVEL_EDITOR`, add from your `EditorPlugin`.
- Engine importer: in every project of this fork, can reuse internal loaders. Script importer: fine for one game's own formats.

Made-up context menu item for a `.lvl` file:

```gdscript
@tool
extends EditorContextMenuPlugin

func _get_menu_options(data: Dictionary) -> void:
	var files: PackedStringArray = data.get(&"selected_files", PackedStringArray())
	if files.size() == 1 and files[0].ends_with(".lvl"):
		add_context_menu_item("Open in Level Editor", _open)

func _open(data: Dictionary) -> void:
	print("Open ", data[&"selected_files"][0])
```

Register: `add_context_menu_plugin(EditorContextMenuPlugin.CONTEXT_SLOT_FILESYSTEM, menu)` in `_enter_tree()`, `remove_context_menu_plugin(menu)` in `_exit_tree()`. Importers: `add_import_plugin()` / `remove_import_plugin()`.

## Checklist
Importer:
- [ ] Stable importer name, visible name, extensions, save extension, resource type.
- [ ] Options `group/name` with hints; shared options in one function.
- [ ] `get_option_visibility()` + `UPDATE_ALL_IF_MODIFIED` where options depend on each other.
- [ ] `import()` reuses runtime code, saves with the extension, returns real errors.
- [ ] Registered with `add_importer()`; `get_format_version()` raised on output change.
- [ ] Test: drop a file in the test project, change options, Reimport, load in GDScript and C#.

Context menu:
- [ ] Right slot; items only when they apply; no file loading in `get_options()`.
- [ ] Item names its target; feedback on failure; undo/redo for changes.
- [ ] Added with `add_context_menu_plugin()`.

See also: [How to add a file format](How-To-Add-A-File-Format), [How to add a dock](How-To-Add-A-Dock), [How to add a new Node or Resource](How-To-Nodes-And-Resources).
