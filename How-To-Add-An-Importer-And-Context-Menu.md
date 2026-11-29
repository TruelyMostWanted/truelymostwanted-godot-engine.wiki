# How to add an importer and a context menu entry

Two small editor extensions that often come together when you add support for a new kind of file:

- **Part A – an importer**: turns a source file (`.wav`, `.png`, `.csv`, …) into a resource the game loads, with options in the **Import** dock.
- **Part B – a context menu entry**: an extra item in a right-click menu, for example "Open in Data Tables Dock" in the FileSystem dock.

The models to copy are the **WAV importer** with the fork's `info/` options (#363), the fork's **CSV Dataset** importer (#393) and the **Data Tables** context menu (#420, #456).

Code links point to a fixed commit, so the line numbers stay correct even when the files change later.

<!-- toc -->
**Contents**

1\. [Importer, loader or context menu?](#importer-loader-or-context-menu)<br>
2\. [Where the files go](#where-the-files-go)<br>
3\. [Names and file layout](#names-and-file-layout)<br>
4\. [Part A: an importer](#part-a-an-importer)<br>
&emsp;4.1\. [How importing works](#how-importing-works)<br>
&emsp;4.2\. [Describe the importer](#describe-the-importer)<br>
&emsp;4.3\. [Import options](#import-options)<br>
&emsp;4.4\. [Show and hide options](#show-and-hide-options)<br>
&emsp;4.5\. [Do the import](#do-the-import)<br>
&emsp;4.6\. [Register the importer](#register-the-importer)<br>
&emsp;4.7\. [When files get reimported](#when-files-get-reimported)<br>
5\. [Part B: a context menu entry](#part-b-a-context-menu-entry)<br>
&emsp;5.1\. [Slots: which menu](#slots-which-menu)<br>
&emsp;5.2\. [Add the items](#add-the-items)<br>
&emsp;5.3\. [Handle the click](#handle-the-click)<br>
&emsp;5.4\. [Register the plugin](#register-the-plugin)<br>
6\. [Our rules](#our-rules)<br>
7\. [Can I do this from GDScript, C# or GDExtension?](#can-i-do-this-from-gdscript-c-or-gdextension)<br>
8\. [Checklist and common mistakes](#checklist-and-common-mistakes)
<!-- /toc -->

## Importer, loader or context menu?

| You want ... | Use |
|---|---|
| a file is converted **once in the editor** into a fast engine format (the game never reads the source file) | an **importer** (`ResourceImporter`) |
| a file is read **as it is**, also at runtime from `user://` (JSON, CSV, a save game) | a **loader** (`ResourceFormatLoader`), see [How to add a file format](How-To-Add-A-File-Format) |
| an action on files or nodes that the user starts by right-click | a **context menu plugin** (`EditorContextMenuPlugin`) |

Many of our formats have both a loader and an importer: the loader reads files at runtime, the importer reuses it in the editor and adds options.

## Where the files go

| What | Folder | Example |
|---|---|---|
| Importers | `editor/import/resource_importer_<name>.h` / `.cpp` | `editor/import/resource_importer_wav.*`, `editor/import/resource_importer_csv_dataset.*` |
| Importer of a module | `modules/<name>/editor/` or the module folder | `modules/interactive_music/` |
| Options shared by several importers | next to the runtime class | `scene/resources/audio/audio_stream_tags.*` (`info/` options of all audio importers) |
| Importer registration | `EditorNode::EditorNode()` in `editor/editor_node.cpp` (or the module's `register_types.cpp`) | |
| Context menu plugins | in the file of the dock or editor they belong to | `editor/data/data_tables_editor.*` |
| Context menu registration | constructor of the `EditorPlugin` | `DataTablesEditorPlugin::DataTablesEditorPlugin()` |

Everything here is editor-only code (`editor/`), so it never ends up in an exported game.

## Names and file layout

- Importer class: `ResourceImporter<Format>` (`ResourceImporterWAV`, `ResourceImporterCSVDataset`), file `resource_importer_<format>.*`.
- Importer **name** (`get_importer_name()`): short, lower case, stable: `"wav"`, `"csv_dataset"`. It is written into every `.import` file, so **never rename it**.
- Option names: `group/name` in `snake_case` (`force/mono`, `edit/loop_mode`, `info/title`). The part before `/` becomes a group in the Import dock.
- Context menu plugin: `EditorContextMenuPlugin<Thing>` (`EditorContextMenuPluginDataTables`), in the file of its dock.

## Part A: an importer

### How importing works

When a file appears in the project, the editor picks an importer for its extension and calls `import()`. The importer writes the result into `.godot/imported/` and the editor writes a small `.import` file next to the source, e.g. `music.wav.import`:

```ini
[remap]
importer="wav"
type="AudioStreamWAV"
path="res://.godot/imported/music.wav-1a2b3c….sample"

[deps]
source_file="res://music.wav"

[params]
force/mono=false
info/title=""
```

(Shortened example.) `[params]` holds the options from the Import dock. When the game loads `res://music.wav`, the engine actually loads the imported file. Commit the `.import` files; `.godot/` is not committed.

### Describe the importer

An importer is a `ResourceImporter` that answers a few questions about itself. See [`resource_importer_wav.h` (lines 35–54)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/import/resource_importer_wav.h#L35-L54) and [`resource_importer_wav.cpp` (lines 37–55)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/import/resource_importer_wav.cpp#L37-L55):

```cpp
String ResourceImporterWAV::get_importer_name() const {
	return "wav"; // Stable id, stored in every .import file.
}

String ResourceImporterWAV::get_visible_name() const {
	return "Microsoft WAV"; // Shown in the "Import As" menu.
}

void ResourceImporterWAV::get_recognized_extensions(List<String> *p_extensions) const {
	p_extensions->push_back("wav"); // Which files it takes.
}

String ResourceImporterWAV::get_save_extension() const {
	return "sample"; // Extension of the file in .godot/imported/.
}

String ResourceImporterWAV::get_resource_type() const {
	return "AudioStreamWAV"; // What the game gets when it loads the file.
}
```

More you can override:

| Method | What for |
|---|---|
| `get_preset_count()` / `get_preset_name()` | presets in the Import dock ("2D Pixel", "3D", …); `0` = none |
| `get_priority_for_file(path)` | when two importers take the same extension: the higher number wins |
| `can_import_threaded()` | `true` if `import()` is safe on a worker thread (faster first import) |
| `get_format_version()` | raise it when your output changes, so every file is imported again |

The fork's **CSV Dataset** importer is a nice small example of priorities: it takes `.csv` files, wins over the translation importer for data files and loses for translation files. It writes nothing at all (`get_save_extension()` returns an empty string), so the CSV is kept as it is and loaded by the CSV loader. See [`resource_importer_csv_dataset.h` (lines 39–58)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/import/resource_importer_csv_dataset.h#L39-L58) and [`.cpp` (lines 52–55)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/import/resource_importer_csv_dataset.cpp#L52-L55):

```cpp
float ResourceImporterCSVDataset::get_priority_for_file(const String &p_path) const {
	// Above CSV Translation (1.0) for data files, below it for translation files.
	return is_translation_file(p_path) ? 0.5 : 2.0;
}
```

### Import options

`get_import_options()` lists the options with the same `PropertyInfo` hints you know from properties ([How to add a new Node or Resource](How-To-Nodes-And-Resources#bind-methods-properties-and-enums)). See [`resource_importer_wav.cpp` (lines 78–92)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/import/resource_importer_wav.cpp#L78-L92):

```cpp
void ResourceImporterWAV::get_import_options(const String &p_path, List<ImportOption> *r_options, int p_preset) const {
	r_options->push_back(ImportOption(PropertyInfo(Variant::BOOL, "force/mono"), false));
	r_options->push_back(ImportOption(PropertyInfo(Variant::BOOL, "force/max_rate", PROPERTY_HINT_NONE, "", PROPERTY_USAGE_DEFAULT | PROPERTY_USAGE_UPDATE_ALL_IF_MODIFIED), false));
	r_options->push_back(ImportOption(PropertyInfo(Variant::FLOAT, "force/max_rate_hz", PROPERTY_HINT_RANGE, "11025,192000,1,exp"), 44100));
	r_options->push_back(ImportOption(PropertyInfo(Variant::INT, "compress/mode", PROPERTY_HINT_ENUM, "PCM (Uncompressed),IMA ADPCM,Quite OK Audio"), 2));
	AudioStreamTags::get_import_options(r_options); // Fork: the shared info/ group (#363).
}
```

Options that **several importers** share go into one function next to the runtime class, and every importer calls it. That's how all audio importers (WAV, MP3, Ogg, Opus) get the same `info/` group for track information. See [`audio_stream_tags.cpp` (lines 792–800)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/resources/audio/audio_stream_tags.cpp#L792-L800):

```cpp
void AudioStreamTags::get_import_options(List<ResourceImporter::ImportOption> *r_options) {
	r_options->push_back(ResourceImporter::ImportOption(PropertyInfo(Variant::BOOL, "info/read_file_tags"), true));
	for (int i = 0; i < int(sizeof(info_fields) / sizeof(info_fields[0])); i++) {
		// info/title, info/artist, ... as String or int.
	}
	r_options->push_back(ResourceImporter::ImportOption(PropertyInfo(Variant::STRING, "info/cover", PROPERTY_HINT_FILE, COVER_PATH_HINT), String()));
}
```

The default of an option is what every existing file gets. Adding an option is safe; **renaming or removing one** loses the user's value.

### Show and hide options

`get_option_visibility()` hides options that make no sense right now. If an option changes the visibility of others, give it `PROPERTY_USAGE_UPDATE_ALL_IF_MODIFIED` (see `force/max_rate` above), so the dock redraws. [`resource_importer_wav.cpp` (lines 57–68)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/import/resource_importer_wav.cpp#L57-L68):

```cpp
bool ResourceImporterWAV::get_option_visibility(const String &p_path, const String &p_option, const HashMap<StringName, Variant> &p_options) const {
	if (p_option == "force/max_rate_hz" && !bool(p_options["force/max_rate"])) {
		return false;
	}
	return true;
}
```

### Do the import

`import()` reads `p_source_file`, applies the options and saves the result to **`p_save_path + "." + get_save_extension()`**. See [`resource_importer_wav.cpp` (lines 94–106)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/import/resource_importer_wav.cpp#L94-L106):

```cpp
Error ResourceImporterWAV::import(ResourceUID::ID p_source_id, const String &p_source_file, const String &p_save_path, const HashMap<StringName, Variant> &p_options, List<String> *r_platform_variants, List<String> *r_gen_files, Variant *r_metadata) {
	// ... options to a Dictionary ...
	Ref<AudioStreamWAV> sample = AudioStreamWAV::load_from_file(p_source_file, options);
	if (sample.is_valid()) {
		AudioStreamTags::apply_import_options(sample.ptr(), p_source_file, p_options);
	}
	ResourceSaver::save(sample, p_save_path + ".sample");
	return OK;
}
```

Tips:

- **Reuse the runtime code.** The importer calls `AudioStreamWAV::load_from_file()`, the same function games use. The importer adds only the options.
- Return a real error (`ERR_FILE_CORRUPT`, `ERR_PARSE_ERROR`, …) when the file is broken, so the editor shows it. Don't crash and don't save half a resource. (The WAV snippet above returns `OK` even if loading failed; for new code, check `sample.is_valid()` and the result of `ResourceSaver::save()`.)
- Other files you create (extracted textures, …) go into `r_gen_files`.

### Register the importer

Engine importers are registered in `EditorNode::EditorNode()`. The fork's lines carry a comment, see [`editor_node.cpp` (lines 8837–8840)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/editor_node.cpp#L8837-L8840):

```cpp
// Truely: data CSVs (#393).
Ref<ResourceImporterCSVDataset> import_csv_dataset;
import_csv_dataset.instantiate();
ResourceFormatImporter::get_singleton()->add_importer(import_csv_dataset);
```

In a module, do the same in `register_types.cpp` at `MODULE_INITIALIZATION_LEVEL_EDITOR`, inside `#ifdef TOOLS_ENABLED`.

### When files get reimported

- The user changes options and clicks **Reimport**.
- The source file changes on disk.
- `get_format_version()` is raised (all files of this importer).
- The `.import` file or the imported file is missing (e.g. fresh clone without `.godot/`).

When you change what `import()` produces, raise `get_format_version()`. Otherwise old projects keep the old result until someone touches the file.

## Part B: a context menu entry

### Slots: which menu

An `EditorContextMenuPlugin` adds items to **one** menu, the *slot*. Each slot passes a dictionary with what was clicked:

| Slot | Menu | Data keys |
|---|---|---|
| `CONTEXT_SLOT_FILESYSTEM` | right-click on files in the FileSystem dock | `selected_files` |
| `CONTEXT_SLOT_FILESYSTEM_CREATE` | FileSystem "Create…" submenu | `base_directory`, `needs_prefix` |
| `CONTEXT_SLOT_SCENE_TREE` | right-click in the Scene dock | `selected_nodes` |
| `CONTEXT_SLOT_SCENE_TABS` | right-click on a scene tab | `selected_scene` |
| `CONTEXT_SLOT_SCRIPT_EDITOR` | script/shader tabs | `selected_resource`, `path` |
| `CONTEXT_SLOT_SCRIPT_EDITOR_CODE` | inside the code editor | `code_edit`, `file_path` |
| `CONTEXT_SLOT_2D_EDITOR` | the 2D viewport | `hovered_nodes`, `mouse_position` |
| `CONTEXT_SLOT_INSPECTOR_PROPERTY` | right-click on a property in the Inspector | `property`, `object` |

The full list is in [`editor_context_menu_plugin.h` (lines 55–64)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/inspector/editor_context_menu_plugin.h#L55-L64) and the class reference of `EditorContextMenuPlugin`.

### Add the items

Every time the menu opens, the editor calls `get_options(data)` (in scripts: `_get_menu_options(data)`). Look at the data and add your items with `add_context_menu_item(name, callable, icon)`. The fork's Data Tables plugin, [`data_tables_editor.cpp` (lines 1342–1357)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/data/data_tables_editor.cpp#L1342-L1357):

```cpp
void EditorContextMenuPluginDataTables::get_options(const OptionsData &p_data) {
	EditorContextMenuPlugin::get_options(p_data);
	const PackedStringArray selected = p_data.get("selected_files", PackedStringArray());
	if (selected.size() != 1) {
		return; // Only for one file.
	}
	// By the type the file loads as, without loading it (a large file opens only when the item is used).
	const String type = ResourceLoader::get_resource_type(selected[0]);
	if (type != "JSON" && !ClassDB::is_parent_class(type, "TextDataFormat")) {
		return; // Not a data file: no items.
	}
	Control *gui_base = EditorNode::get_singleton()->get_gui_base();
	add_context_menu_item(TTR("Open as Text"), callable_mp(this, &EditorContextMenuPluginDataTables::_open_text), gui_base->get_editor_theme_icon(SNAME("TextFile")));
	add_context_menu_item(TTR("Open in Data Tables Dock"), callable_mp(this, &EditorContextMenuPluginDataTables::_open_data_tables), gui_base->get_editor_theme_icon(SNAME("Grid")));
	add_context_menu_item(TTR("Open in Data Tree Dock"), callable_mp(this, &EditorContextMenuPluginDataTables::_open_data_tree), gui_base->get_editor_theme_icon(SNAME("Tree")));
}
```

Keep `get_options()` **fast**: it runs on every right-click. Decide by the type (`ResourceLoader::get_resource_type()`), not by loading the file. Load only when the item is clicked.

The header, [`data_tables_editor.h` (lines 224–234)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/data/data_tables_editor.h#L224-L234):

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

### Handle the click

The callable gets the **same dictionary** again. Load, act, and give feedback if it doesn't work (a toast, not a silent no-op). [`data_tables_editor.cpp` (lines 1329–1340)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/data/data_tables_editor.cpp#L1329-L1340):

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

If the click changes a resource or the scene, use `EditorUndoRedoManager` ([How to add a dock](How-To-Add-A-Dock#undo-and-redo)).

### Register the plugin

The `EditorPlugin` of the feature creates it and adds it to its slot. [`data_tables_editor.cpp` (lines 1377–1385)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/data/data_tables_editor.cpp#L1377-L1385):

```cpp
DataTablesEditorPlugin::DataTablesEditorPlugin() {
	// ... the dock ...
	context_menu_plugin.instantiate();
	add_context_menu_plugin(EditorContextMenuPlugin::CONTEXT_SLOT_FILESYSTEM, context_menu_plugin);
}
```

One plugin object = one slot. For two menus, create two plugins.

## Our rules

- **"Open in …" lives in the context menu**, never as a button in the Inspector or a dock ([How to add a dock](How-To-Add-A-Dock#our-rules-for-docks)). The dock also opens by itself when the file is selected; the menu item is the manual way.
- **Name the target** in the item: "Open in Data Tables Dock", not "Open".
- **Fast menus:** no loading in `get_options()`.
- **Importer names and option names are forever.** Pick them carefully; changing them breaks `.import` files of every project.
- **Same code at runtime and in the importer.** The importer only adds editor options on top of a loader that games can use too.
- **Think of the Web export:** imported files end up in the PCK, so pick an output that is small and quick to load.

## Can I do this from GDScript, C# or GDExtension?

Yes, both. Importers are `EditorImportPlugin` (registered with `add_import_plugin()`), context menus are `EditorContextMenuPlugin` (registered with `add_context_menu_plugin()`), both from an [editor plugin](https://docs.godotengine.org/en/latest/tutorials/plugins/editor/import_plugins.html).

**GDScript** – an importer for a made-up `.lvl` text format:
```gdscript
@tool
extends EditorImportPlugin

func _get_importer_name() -> String:
	return "my_game.level"

func _get_visible_name() -> String:
	return "Level"

func _get_recognized_extensions() -> PackedStringArray:
	return ["lvl"]

func _get_save_extension() -> String:
	return "res"

func _get_resource_type() -> String:
	return "Resource"

func _get_preset_count() -> int:
	return 0

func _get_import_order() -> int:
	return 0

func _get_priority() -> float:
	return 1.0

func _get_import_options(path: String, preset_index: int) -> Array[Dictionary]:
	return [{"name": "level/compress", "default_value": true}]

func _import(source_file: String, save_path: String, options: Dictionary, platform_variants: Array[String], gen_files: Array[String]) -> Error:
	var text := FileAccess.get_file_as_string(source_file)
	if text.is_empty():
		return ERR_FILE_CORRUPT
	var level := MyLevel.new()
	level.load_from_text(text) # your own code
	return ResourceSaver.save(level, "%s.%s" % [save_path, _get_save_extension()])
```

**GDScript** – a context menu item in the FileSystem dock:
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

Register both from your `EditorPlugin`:
```gdscript
func _enter_tree() -> void:
	importer = preload("level_importer.gd").new()
	add_import_plugin(importer)
	menu = preload("level_menu.gd").new()
	add_context_menu_plugin(EditorContextMenuPlugin.CONTEXT_SLOT_FILESYSTEM, menu)

func _exit_tree() -> void:
	remove_import_plugin(importer)
	remove_context_menu_plugin(menu)
```

**C#** – the same virtuals with PascalCase names (`_GetImporterName`, `_Import`, `_GetMenuOptions`, …), classes `partial` and `[Tool]`:
```csharp
#if TOOLS
using Godot;

[Tool]
public partial class LevelMenu : EditorContextMenuPlugin
{
    public override void _GetMenuOptions(Godot.Collections.Dictionary<StringName, Variant> data)
    {
        string[] files = data["selected_files"].AsStringArray();
        if (files.Length == 1 && files[0].EndsWith(".lvl"))
        {
            AddContextMenuItem("Open in Level Editor", Callable.From<Godot.Collections.Dictionary>(Open));
        }
    }

    private void Open(Godot.Collections.Dictionary data)
    {
        GD.Print("Open ", data["selected_files"].AsStringArray()[0]);
    }
}
#endif
```

**C++ (GDExtension)**: subclass `EditorImportPlugin` / `EditorContextMenuPlugin` from `godot_cpp` with the same `_`-prefixed virtuals, register at `MODULE_INITIALIZATION_LEVEL_EDITOR`, and add them from your `EditorPlugin`.

Engine or script? An engine importer is available in every project of this fork and can reuse internal loaders; a script importer is fine for one game's own formats.

## Checklist and common mistakes

Importer:
- [ ] Stable `get_importer_name()`, clear `get_visible_name()`, extensions, save extension, resource type.
- [ ] Options named `group/name`, with hints; shared options in one function next to the runtime class.
- [ ] `get_option_visibility()` + `PROPERTY_USAGE_UPDATE_ALL_IF_MODIFIED` where options depend on each other.
- [ ] `import()` reuses runtime code, saves to `p_save_path + "." + extension`, returns real errors.
- [ ] Registered with `ResourceFormatImporter::add_importer()`.
- [ ] `get_format_version()` raised when the output changes.
- [ ] Test: drop a file into the test project, change options, Reimport, load it in GDScript and C#.

Context menu:
- [ ] Right slot; checks the data and adds items only when they apply.
- [ ] No file loading in `get_options()`.
- [ ] The item names its target; feedback when it can't do it; undo/redo for changes.
- [ ] Added with `add_context_menu_plugin()`.

Typical errors:

- *My importer is not used* → another importer has a higher priority for the extension, or the file has an old `.import` with another `importer=` (choose it in **Import As** and Reimport).
- *Options changed but the file didn't* → you didn't click Reimport, or `import()` ignores the option.
- *The game loads nothing* → `import()` saved to a path without the save extension.
- *The right-click menu is slow* → the plugin loads files in `get_options()`.

See also: [How to add a file format](How-To-Add-A-File-Format), [How to add a dock](How-To-Add-A-Dock), [How to add a new Node or Resource](How-To-Nodes-And-Resources).
