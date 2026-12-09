# How to add a dock

A **dock** is a panel of the editor: Scene, FileSystem, Inspector, and bottom panels like Animation or our [Data Tables](Data-Docks). This page adds your own, copying the **SpriteSheet** dock ([Sprite Sheet](Sprite-Sheet)) and the **Data Tables** dock.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [How a dock works](#how-a-dock-works)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Naming](#naming)<br>
5\. [Step 1: The dock](#step-1-the-dock)<br>
6\. [Step 2: The plugin](#step-2-the-plugin)<br>
7\. [Step 3: Register the plugin](#step-3-register-the-plugin)<br>
8\. [Step 4: Undo and redo](#step-4-undo-and-redo)<br>
9\. [Step 5: Files that move or disappear](#step-5-files-that-move-or-disappear)<br>
10\. [Watch out](#watch-out)<br>
11\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
12\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Write the dock: a class that inherits `EditorDock`, set up in its constructor.
2. Write the plugin: `handles()`, `edit()`, `make_visible()`.
3. Create the dock once in the plugin and add it to the `EditorDockManager`.
4. Register the plugin in `register_editor_types.cpp`.
5. Route every change through `EditorUndoRedoManager`.
6. Playtest in the editor.

## How a dock works
| Class | Job | Example |
|---|---|---|
| `EditorDock` (the dock) | The panel: title, icon, slot, controls. Edits *one object* it is given. | `SpriteSheetEditor`, `DataTablesEditor` |
| `EditorPlugin` (the plugin) | Decides *when*: "this is mine" (`handles`), "edit it" (`edit`), "show" (`make_visible`). | `SpriteSheetEditorPlugin` |

- You click a `SpriteSheet`; the editor asks every plugin "do you handle this?"; ours says yes and passes it to the dock.
- The dock never looks at the selection itself.

## Where the files go
| What | Where |
|---|---|
| Dock + plugin for a resource or node | [`editor/scene/texture/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/scene/texture) (`sprite_sheet_editor_plugin.h` / `.cpp`), or next to similar editors |
| Data docks | [`editor/data/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/data) |
| Dock of an optional module | [`modules/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules) `<name>/editor/` |
| Registration | [`editor/register_editor_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/register_editor_types.cpp) |
| Tab icon | [`editor/icons/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/icons) `<Name>.svg` |
| Tests | [`tests/editor/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/tests/editor) |

- Everything under `editor/` is compiled only into the editor, never into an exported game. That is right for a tool.
- Editor code in `scene/` or `core/` needs `#ifdef TOOLS_ENABLED`.

## Naming
- One file pair holds both classes: `<thing>_editor_plugin.h` / `.cpp`.
- Dock `<Thing>Editor`, plugin `<Thing>EditorPlugin`.
- A dock not tied to one class gets its own file (`data_table_editor.h`).
- Bottom-dock shortcuts: `bottom_panels/toggle_<name>_bottom_panel`.

## Step 1: The dock
- Inherit `EditorDock` and set everything in the **constructor**.

<!-- embed: editor/data/data_table_editor.cpp#L1562-L1570 -->
```cpp
DataTableEditor::DataTableEditor() {
    singleton = this;
    set_name(TTRC("Data Table"));
    set_icon_name("Grid");
    set_dock_shortcut(ED_SHORTCUT_AND_COMMAND("bottom_panels/toggle_data_table_bottom_panel", TTRC("Toggle Data Tables Dock")));
    set_default_slot(EditorDock::DOCK_SLOT_BOTTOM);
    set_available_layouts(EditorDock::DOCK_LAYOUT_HORIZONTAL | EditorDock::DOCK_LAYOUT_FLOATING);
    set_global(false);
    set_transient(true);
```
<sub>[`editor/data/data_table_editor.cpp`, lines 1562–1570](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/cb3ad56ea71ccbcd8e6c737f7edc13c4fb270338/editor/data/data_table_editor.cpp#L1562-L1570)</sub>
<!-- /embed -->

| Setting | Rule of thumb |
|---|---|
| `default_slot` | Wide things (tables, timelines) at `DOCK_SLOT_BOTTOM`, narrow lists on the side. `DOCK_SLOT_MAIN_SCREEN` makes a tab ([How to add a main screen tab](How-To-Add-A-Main-Screen-Tab)). |
| `available_layouts` | Allow what works: `VERTICAL` (side), `HORIZONTAL` (bottom), `FLOATING`, `MAIN_SCREEN`. |
| `global` | `false` for docks of one kind of object: it appears only when its plugin asks. |
| `transient` | `true`: layouts move it but never open or close it. |

- Add a public `edit(const Ref<...> &)` that takes the object (or `null`), reconnects `changed` and refreshes.
- Multiply pixel sizes by `EDSCALE` and set a minimum height, so it works on HiDPI.
- Set icons in `NOTIFICATION_THEME_CHANGED` with `get_editor_theme_icon()`, not in the constructor.

## Step 2: The plugin
- Create the dock once, add it to the dock manager, close it until needed.

<!-- embed: editor/scene/texture/sprite_sheet_editor_plugin.cpp#L1507-L1535 -->
```cpp
void SpriteSheetEditorPlugin::edit(Object *p_object) {
    // Keep the last atlas when the selection moves to a node, so "Assign to Selected Nodes" works.
    Ref<SpriteSheet> atlas(Object::cast_to<SpriteSheet>(p_object));
    if (atlas.is_valid()) {
        atlas_editor->edit(atlas);
    }
}

bool SpriteSheetEditorPlugin::handles(Object *p_object) const {
    return Object::cast_to<SpriteSheet>(p_object) != nullptr;
}

void SpriteSheetEditorPlugin::make_visible(bool p_visible) {
    // The dock stays open when another object is edited; it is closed by the user.
    if (p_visible) {
        atlas_editor->make_visible();
    }
}

SpriteSheetEditorPlugin::SpriteSheetEditorPlugin() {
    atlas_editor = memnew(SpriteSheetEditor);
    atlas_editor->set_custom_minimum_size(Size2(0, 300) * EDSCALE);
    EditorDockManager::get_singleton()->add_dock(atlas_editor);
    atlas_editor->close();

    Ref<EditorInspectorPluginSpriteSheet> inspector_plugin;
    inspector_plugin.instantiate();
    add_inspector_plugin(inspector_plugin);
}
```
<sub>[`editor/scene/texture/sprite_sheet_editor_plugin.cpp`, lines 1507–1535](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/scene/texture/sprite_sheet_editor_plugin.cpp#L1507-L1535)</sub>
<!-- /embed -->

<!-- embed: editor/scene/texture/sprite_sheet_editor_plugin.h#L271-L283 -->
```cpp
class SpriteSheetEditorPlugin : public EditorPlugin {
    GDCLASS(SpriteSheetEditorPlugin, EditorPlugin);

    SpriteSheetEditor *atlas_editor = nullptr;

public:
    virtual String get_plugin_name() const override { return "SpriteSheet"; }
    virtual void edit(Object *p_object) override;
    virtual bool handles(Object *p_object) const override;
    virtual void make_visible(bool p_visible) override;

    SpriteSheetEditorPlugin();
};
```
<sub>[`editor/scene/texture/sprite_sheet_editor_plugin.h`, lines 271–283](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/scene/texture/sprite_sheet_editor_plugin.h#L271-L283)</sub>
<!-- /embed -->

- `edit()` **ignores `null`** and `make_visible(false)` **does nothing**. The dock stays on the last object until the user closes it, like Godot's Animation dock.
- The plugin may also call `add_inspector_plugin(...)` for a preview ([How to change the Inspector of a Resource](How-To-Customize-The-Inspector)).

## Step 3: Register the plugin
- One line in [`editor/register_editor_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/register_editor_types.cpp), plus the include.
- In a module: the same line in `register_types.cpp`, inside `MODULE_INITIALIZATION_LEVEL_EDITOR` and `#ifdef TOOLS_ENABLED`.

<!-- embed: editor/register_editor_types.cpp#L303 -->
```cpp
EditorPlugins::add_by_type<SpriteSheetEditorPlugin>();
```
<sub>[`editor/register_editor_types.cpp`, line 303](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/register_editor_types.cpp#L303)</sub>
<!-- /embed -->

## Step 4: Undo and redo
- One `EditorUndoRedoManager` action per user change, with a readable name.
- Pass the edited object as context, so the step lands in *its* history.
- Do and undo methods are called by name: they must be **bound** methods of the resource.

<!-- embed: editor/scene/texture/sprite_sheet_editor_plugin.cpp#L111-L115 -->
```cpp
EditorUndoRedoManager *undo_redo = EditorUndoRedoManager::get_singleton();
undo_redo->create_action(TTR("Rename Region"), UndoRedo::MERGE_DISABLE, p_atlas.ptr());
undo_redo->add_do_method(p_atlas.ptr(), "rename_region", p_from, p_to);
undo_redo->add_undo_method(p_atlas.ptr(), "rename_region", p_to, p_from);
undo_redo->commit_action();
```
<sub>[`editor/scene/texture/sprite_sheet_editor_plugin.cpp`, lines 111–115](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/scene/texture/sprite_sheet_editor_plugin.cpp#L111-L115)</sub>
<!-- /embed -->

## Step 5: Files that move or disappear
- A dock that edits a **file** listens to the FileSystem dock: moved → update the tab, removed → close it.

<!-- embed: editor/data/data_table_editor.cpp#L1383-L1388 -->
```cpp
    if (p_what == NOTIFICATION_READY) {
        if (FileSystemDock::get_singleton()) {
            FileSystemDock::get_singleton()->connect(SNAME("files_moved"), callable_mp(this, &DataTableEditor::_file_moved));
            FileSystemDock::get_singleton()->connect(SNAME("folder_moved"), callable_mp(this, &DataTableEditor::_file_moved));
            FileSystemDock::get_singleton()->connect(SNAME("file_removed"), callable_mp(this, &DataTableEditor::_file_removed));
            FileSystemDock::get_singleton()->connect(SNAME("folder_removed"), callable_mp(this, &DataTableEditor::_folder_removed));
```
<sub>[`editor/data/data_table_editor.cpp`, lines 1383–1388](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/cb3ad56ea71ccbcd8e6c737f7edc13c4fb270338/editor/data/data_table_editor.cpp#L1383-L1388)</sub>
<!-- /embed -->

## Watch out
Rules from playtests of our docks ([`truely/ARCHITECTURE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/ARCHITECTURE.md), 6 and 7):

- **No "Open in … Dock" buttons** in the Inspector or toolbars. The dock opens through `handles()` and `make_visible()`. The FileSystem context menu may keep "Open in …".
- **The Inspector is a preview**, the dock edits. Actions on the file may stay buttons there (an `EditorInspectorActionButton`); never a button that opens a dock.
- **Big lists:** `DataTableGrid` (draws visible rows only), not a `Tree` with thousands of items.
- **Follow the object:** connect to its `changed` signal. Never poll per frame.
- **Fit on resize:** a dock may open hidden. Refit on `NOTIFICATION_RESIZED` until the user zooms.
- *Dock never shows up* → plugin not registered, `handles()` false (class name?), or `set_global(false)` and `make_visible()` never called.
- *Icons wrong after a theme switch* → set in the constructor, not in `NOTIFICATION_THEME_CHANGED`.
- *Ctrl+Z does nothing* → a button handler changed the object directly.

## From GDScript, C# or GDExtension?
Yes. Script plugins use the same `EditorDock`. You need an [editor plugin](https://docs.godotengine.org/en/latest/tutorials/plugins/editor/making_plugins.html) (`addons/<name>/plugin.cfg` + script). The dock only exists in projects with the addon enabled.

- **GDScript:** `EditorDock.new()`, set `title`, `default_slot`, `available_layouts`, then `add_dock(dock)` / `remove_dock(dock)`.
- **C#:** same, `[Tool]` and `partial`, `EditorDock.DockSlot.Bottom`, `AddDock(_dock)`.
- **C++ (GDExtension):** the same `EditorPlugin` subclass with `godot_cpp`; register at `MODULE_INITIALIZATION_LEVEL_EDITOR` with `GDREGISTER_INTERNAL_CLASS` and `EditorPlugins::add_by_type<>()`. No `plugin.cfg`.

```gdscript
@tool
extends EditorPlugin

var dock: EditorDock

func _enter_tree() -> void:
	dock = EditorDock.new()
	dock.title = "My Dock"
	dock.default_slot = EditorDock.DOCK_SLOT_BOTTOM
	add_dock(dock)

func _exit_tree() -> void:
	remove_dock(dock)
	dock.queue_free()
```

## Checklist
- [ ] Inherits `EditorDock`; name, icon, slot, layouts set in the constructor.
- [ ] Plugin with `handles()`, `edit()`, `make_visible()`; `edit(null)` and `make_visible(false)` keep the dock.
- [ ] `add_by_type<...>()` in `register_editor_types.cpp`.
- [ ] Every edit through `EditorUndoRedoManager`.
- [ ] `EDSCALE`, minimum height, icons in `NOTIFICATION_THEME_CHANGED`.
- [ ] Files: reacts to move, rename and delete.
- [ ] No "Open in …" buttons.
- [ ] Playtest: select → dock opens; select something else → dock stays; Ctrl+Z works; no errors in Output.

See also: [How to add a main screen tab](How-To-Add-A-Main-Screen-Tab), [How to choose a class kind](How-To-Nodes-And-Resources).
