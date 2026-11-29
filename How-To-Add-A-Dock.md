# How to add a dock

A **dock** is a panel of the editor: Scene, FileSystem and Inspector are docks, and so are the bottom panels like Animation, Output or our [Data Tables](Data-Docks). This page shows how to add your own, using the **SpriteSheet** dock ([Sprite Sheet](Sprite-Sheet)) and the **Data Tables** dock of this fork as the models to copy.

Code links point to a fixed commit, so the line numbers stay correct even when the files change later.

<!-- toc -->
**Contents**

1\. [How a dock works](#how-a-dock-works)<br>
2\. [Where the files go](#where-the-files-go)<br>
3\. [Names and file layout](#names-and-file-layout)<br>
4\. [Step by step](#step-by-step)<br>
&emsp;4.1\. [The dock: an EditorDock](#the-dock-an-editordock)<br>
&emsp;4.2\. [The plugin: decides when the dock is shown](#the-plugin-decides-when-the-dock-is-shown)<br>
&emsp;4.3\. [Register the plugin](#register-the-plugin)<br>
&emsp;4.4\. [Undo and redo](#undo-and-redo)<br>
&emsp;4.5\. [Files that move or disappear](#files-that-move-or-disappear)<br>
5\. [Our rules for docks](#our-rules-for-docks)<br>
6\. [Can I do this from GDScript, C# or GDExtension?](#can-i-do-this-from-gdscript-c-or-gdextension)<br>
7\. [Checklist and common mistakes](#checklist-and-common-mistakes)
<!-- /toc -->

## How a dock works

Two classes work together:

| Class | Job | Example |
|---|---|---|
| **`EditorDock`** (your dock) | The panel itself: its title, icon, where it sits, and the controls inside. It edits *one object* it is given. | `SpriteSheetEditor`, `DataTablesEditor` |
| **`EditorPlugin`** (your plugin) | Decides *when* the dock is needed: "this object belongs to me" (`handles`), "edit this one" (`edit`), "show yourself" (`make_visible`). | `SpriteSheetEditorPlugin` |

So when you click a `SpriteSheet` resource, the editor asks every plugin "do you handle this?". Ours says yes, passes the resource to the dock, and the dock opens. The dock itself never looks at the selection.

## Where the files go

| What | Folder | Example |
|---|---|---|
| Dock + plugin for a resource or node | `editor/<area>/` next to similar editors | `editor/scene/texture/sprite_sheet_editor_plugin.h` / `.cpp` |
| Data docks | `editor/data/` | `editor/data/data_tables_editor.h` / `.cpp` |
| Dock of an optional module | `modules/<name>/editor/` | `modules/flow_graph/editor/` |
| Registration | `editor/register_editor_types.cpp` | `EditorPlugins::add_by_type<SpriteSheetEditorPlugin>();` |
| Icon of the dock tab | `editor/icons/<Name>.svg` | `editor/icons/SpriteSheet.svg` |
| Tests | `tests/editor/...` | `tests/editor/scene/test_sprite_sheet_editor_plugin.cpp` |

Everything under `editor/` is only compiled into the **editor**, never into an exported game. That's what you want: a dock is a tool, not game code. If you ever need editor code inside `scene/` or `core/`, wrap it in `#ifdef TOOLS_ENABLED`.

## Names and file layout

- One file pair holds both classes: `<thing>_editor_plugin.h` / `.cpp`.
- The dock is called `<Thing>Editor` (`SpriteSheetEditor`), the plugin `<Thing>EditorPlugin` (`SpriteSheetEditorPlugin`).
- A dock that stands on its own (not tied to one class) gets its own file: `data_tables_editor.h`.
- Shortcuts are named `bottom_panels/toggle_<name>_bottom_panel` for bottom docks.

## Step by step

### The dock: an EditorDock

Your dock inherits `EditorDock` and sets everything about itself **in the constructor**. Compare [`sprite_sheet_editor_plugin.cpp` (lines 1208–1216)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/scene/texture/sprite_sheet_editor_plugin.cpp#L1208-L1216) and [`data_tables_editor.cpp` (lines 1094–1103)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/data/data_tables_editor.cpp#L1094-L1103):

```cpp
DataTablesEditor::DataTablesEditor() {
	set_name(TTRC("Data Tables"));           // 1. Title of the tab (translatable).
	set_icon_name("Grid");                    // 2. An icon from editor/icons/.
	set_dock_shortcut(ED_SHORTCUT_AND_COMMAND("bottom_panels/toggle_data_tables_bottom_panel", TTRC("Toggle Data Tables Dock")));
	set_default_slot(EditorDock::DOCK_SLOT_BOTTOM); // 3. Where it opens the first time.
	set_available_layouts(EditorDock::DOCK_LAYOUT_HORIZONTAL | EditorDock::DOCK_LAYOUT_FLOATING); // 4. Where the user may move it.
	set_global(false);    // 5. Not in the Editor > Editor Docks menu: it opens by itself when needed.
	set_transient(true);  //    Layouts only move it, never open or close it.

	VBoxContainer *main_vb = memnew(VBoxContainer); // 6. Then build the content.
	add_child(main_vb);
	// ...
}
```

The most important choices:

| Setting | Values | Rule of thumb |
|---|---|---|
| `default_slot` | `DOCK_SLOT_LEFT_UL` … `DOCK_SLOT_RIGHT_BR` (the four corners of the left and right side), `DOCK_SLOT_BOTTOM`, `DOCK_SLOT_MAIN_SCREEN` | Wide things (tables, timelines) at the bottom, narrow lists on the side. `MAIN_SCREEN` makes it a tab like 2D or 3D, see [How to add a main screen tab](How-To-Add-A-Main-Screen-Tab). |
| `available_layouts` | `DOCK_LAYOUT_VERTICAL` (side), `HORIZONTAL` (bottom), `FLOATING` (own window), `MAIN_SCREEN` | Allow what really works for your content. |
| `global` | `true`: always available in the menu. `false`: only appears when its plugin says so | Docks for one kind of object: `false`. |
| `transient` | `true`: layouts don't open/close it | Same as above: `true`. |

Then a public `edit()` method takes the object to edit (or `null`). Keep the reference, rebuild the view:

```cpp
void SpriteSheetEditor::edit(const Ref<SpriteSheet> &p_atlas) {
	// Disconnect from the old one, remember the new one, connect to its `changed`, refresh.
}
```

Two small things that matter:

- **Sizes:** multiply every pixel number by `EDSCALE`, so it looks right on HiDPI screens, and give the dock a minimum height so it stays usable: `set_custom_minimum_size(Size2(0, 300) * EDSCALE)`.
- **Icons:** don't set icons in the constructor. Set them in `NOTIFICATION_THEME_CHANGED` with `get_editor_theme_icon(SNAME("Add"))`, so they follow theme changes.

### The plugin: decides when the dock is shown

The plugin creates the dock once, adds it to the dock manager and closes it until it's needed. Copy [`sprite_sheet_editor_plugin.cpp` (lines 1507–1535)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/scene/texture/sprite_sheet_editor_plugin.cpp#L1507-L1535):

```cpp
bool SpriteSheetEditorPlugin::handles(Object *p_object) const {
	return Object::cast_to<SpriteSheet>(p_object) != nullptr; // "This object is mine."
}

void SpriteSheetEditorPlugin::edit(Object *p_object) {
	// Keep the last atlas when the selection moves to a node, so "Assign to Selected Nodes" works.
	Ref<SpriteSheet> atlas(Object::cast_to<SpriteSheet>(p_object));
	if (atlas.is_valid()) {
		atlas_editor->edit(atlas);
	}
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
	atlas_editor->close(); // Hidden until a SpriteSheet is selected.
}
```

And the header, [`sprite_sheet_editor_plugin.h` (lines 271–283)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/scene/texture/sprite_sheet_editor_plugin.h#L271-L283):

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

Notice two deliberate choices:

- `edit()` **ignores `null`** and `make_visible(false)` **does nothing**. The dock stays on the last object until the user closes it or picks another matching object. That's how Godot's Animation dock behaves too, and it lets you select nodes while the dock still shows your resource.
- The plugin can also add an **Inspector plugin** in its constructor (`add_inspector_plugin(...)`), for a preview in the Inspector. See [How to change the Inspector of a Resource](How-To-Customize-The-Inspector).

### Register the plugin

One line in `editor/register_editor_types.cpp`, [line 303](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/register_editor_types.cpp#L303), plus the include at the top:

```cpp
#include "editor/scene/texture/sprite_sheet_editor_plugin.h"

EditorPlugins::add_by_type<SpriteSheetEditorPlugin>();
```

For a module, the same line goes into the module's `register_types.cpp`, inside `if (p_level == MODULE_INITIALIZATION_LEVEL_EDITOR)` and `#ifdef TOOLS_ENABLED`.

### Undo and redo

Every change the user makes in the dock goes through `EditorUndoRedoManager`, one step per action, with a readable name. Pass the edited object as the context so the step lands in *its* history (the scene's or the resource's). See [`sprite_sheet_editor_plugin.cpp` (lines 111–115)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/scene/texture/sprite_sheet_editor_plugin.cpp#L111-L115):

```cpp
EditorUndoRedoManager *undo_redo = EditorUndoRedoManager::get_singleton();
undo_redo->create_action(TTR("Rename Region"), UndoRedo::MERGE_DISABLE, p_atlas.ptr());
undo_redo->add_do_method(p_atlas.ptr(), "rename_region", p_from, p_to);
undo_redo->add_undo_method(p_atlas.ptr(), "rename_region", p_to, p_from);
undo_redo->commit_action();
```

The do and undo methods are called by name, so they must be **bound** methods of the resource.

Never change the object directly from a button handler: then Ctrl+Z does nothing and the file is not marked as changed.

### Files that move or disappear

If your dock edits a **file**, listen to the FileSystem dock: a renamed file must update its tab, a deleted file must close it. See [`data_tables_editor.cpp` (lines 986–993)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/data/data_tables_editor.cpp#L986-L993):

```cpp
if (p_what == NOTIFICATION_READY) {
	FileSystemDock::get_singleton()->connect(SNAME("files_moved"), callable_mp(this, &DataTablesEditor::_file_moved));
	FileSystemDock::get_singleton()->connect(SNAME("file_removed"), callable_mp(this, &DataTablesEditor::_file_removed));
}
```

## Our rules for docks

These come from playtests of the existing docks. Please keep them:

- **No "Open in … Dock" buttons** anywhere (not in the Inspector, not in toolbars). The dock opens by itself through `handles()` and `make_visible()`. The FileSystem context menu may keep "Open in …".
- **The Inspector is a preview**, the dock is where you edit. Actions on the file itself (Validate, Save POT…) can stay buttons in the Inspector.
- **Big lists:** use `DataGrid` (only draws the visible rows) instead of a `Tree` with thousands of items.
- **The dock follows its object:** connect to the resource's `changed` signal and refresh. Don't poll every frame.
- **Fit on resize:** a dock often opens hidden and grows afterwards. If your view zooms to fit the content, fit again on `NOTIFICATION_RESIZED` until the user zooms by hand.

The long version with reasons: [`truely/ARCHITECTURE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/ARCHITECTURE.md), sections 6 and 7.

## Can I do this from GDScript, C# or GDExtension?

Yes. Script plugins use the same `EditorDock` class as the engine. You need an [editor plugin](https://docs.godotengine.org/en/latest/tutorials/plugins/editor/making_plugins.html) (`addons/<name>/plugin.cfg` + script) in your project.

**GDScript**
```gdscript
@tool
extends EditorPlugin

var dock: EditorDock

func _enter_tree() -> void:
	dock = EditorDock.new()
	dock.title = "My Dock"
	dock.default_slot = EditorDock.DOCK_SLOT_BOTTOM
	dock.available_layouts = EditorDock.DOCK_LAYOUT_HORIZONTAL | EditorDock.DOCK_LAYOUT_FLOATING
	dock.add_child(preload("res://addons/my_dock/my_dock.tscn").instantiate())
	add_dock(dock)

func _exit_tree() -> void:
	remove_dock(dock)
	dock.queue_free()

func _handles(object: Object) -> bool:
	return object is MyCutscene

func _make_visible(visible: bool) -> void:
	if visible:
		dock.make_visible()
```

**C#** (class must be `partial` and marked `[Tool]`; point `plugin.cfg` at the `.cs` file)
```csharp
#if TOOLS
using Godot;

[Tool]
public partial class MyDockPlugin : EditorPlugin
{
    private EditorDock _dock;

    public override void _EnterTree()
    {
        _dock = new EditorDock();
        _dock.Title = "My Dock";
        _dock.DefaultSlot = EditorDock.DockSlot.Bottom;
        _dock.AddChild(GD.Load<PackedScene>("res://addons/my_dock/my_dock.tscn").Instantiate());
        AddDock(_dock);
    }

    public override void _ExitTree()
    {
        RemoveDock(_dock);
        _dock.QueueFree();
    }
}
#endif
```

**C++ (GDExtension)**: write the same `EditorPlugin` subclass with `godot_cpp`, register it at `MODULE_INITIALIZATION_LEVEL_EDITOR` with `GDREGISTER_INTERNAL_CLASS(MyDockPlugin);` and `EditorPlugins::add_by_type<MyDockPlugin>();`. No `plugin.cfg` needed then.

The difference to the engine: a script dock only exists in projects that have the addon enabled. An engine dock is in every project of this fork.

## Checklist and common mistakes

- [ ] Dock inherits `EditorDock`; name, icon, slot, layouts set in the constructor.
- [ ] Plugin with `handles()`, `edit()`, `make_visible()`; `edit(null)` and `make_visible(false)` don't close the dock.
- [ ] `add_by_type<...>()` in `register_editor_types.cpp`.
- [ ] Every edit through `EditorUndoRedoManager`.
- [ ] Sizes with `EDSCALE`, minimum height set, icons set in `NOTIFICATION_THEME_CHANGED`.
- [ ] For files: reacts to move, rename and delete.
- [ ] No "Open in …" buttons.
- [ ] Editor playtest: select the object → dock opens; select something else → dock stays; Ctrl+Z works; no errors in the Output.

Typical errors:

- *Dock never shows up* → plugin not registered, or `handles()` returns `false` (check the class name), or `set_global(false)` without `make_visible()` being called.
- *Icons are missing or wrong after switching the theme* → icons set in the constructor instead of `NOTIFICATION_THEME_CHANGED`.

See also: [How to add a main screen tab](How-To-Add-A-Main-Screen-Tab), [How to add a new Node or Resource](How-To-Nodes-And-Resources).
