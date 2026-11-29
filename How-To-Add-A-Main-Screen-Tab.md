# How to add a main screen tab

The **main screen** is the big area in the middle of the editor with the tabs **2D**, **3D**, **Script**, **Game** and **AssetLib** at the top. This page shows how to add your own tab there, for a tool that needs a lot of room (a level editor, a graph editor, a big table).

Code links point to a fixed commit, so the line numbers stay correct even when the files change later.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Tab or dock?](#tab-or-dock)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Step by step](#step-by-step)<br>
&emsp;4.1\. [The tab: an EditorDock in the main screen](#the-tab-an-editordock-in-the-main-screen)<br>
&emsp;4.2\. [The plugin](#the-plugin)<br>
&emsp;4.3\. [A shortcut (optional)](#a-shortcut-optional)<br>
&emsp;4.4\. [Register the plugin](#register-the-plugin)<br>
5\. [Can I do this from GDScript, C# or GDExtension?](#can-i-do-this-from-gdscript-c-or-gdextension)<br>
6\. [Checklist and common mistakes](#checklist-and-common-mistakes)
<!-- /toc -->

## How it works

Good news: **a main screen tab is just a dock.** In this engine (Godot 4.8) the tabs 2D, 3D, Script and Game are all `EditorDock`s that sit in a special slot, `DOCK_SLOT_MAIN_SCREEN`. So everything from [How to add a dock](How-To-Add-A-Dock) applies; you only change the slot and the allowed layouts.

You can see it in the 2D tab itself, [`canvas_item_editor_plugin.cpp` (lines 3926–3932)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/scene/canvas_item_editor_plugin.cpp#L3926-L3932):

```cpp
CanvasItemEditor::CanvasItemEditor() {
	set_name(TTRC("2D"));
	set_icon_name("2D");
	set_available_layouts(EditorDock::DOCK_LAYOUT_MAIN_SCREEN | EditorDock::DOCK_LAYOUT_FLOATING);
	set_default_slot(EditorDock::DOCK_SLOT_MAIN_SCREEN);
	set_dock_shortcut(ED_GET_SHORTCUT("editor/editor_2d"));
	set_allow_switch_screen(true);
```

The older way (`has_main_screen()` returning `true` and adding your control to `EditorInterface.get_editor_main_screen()`) still works, but it is **deprecated**. Don't use it for new code.

## Tab or dock?

| Use a main screen tab when ... | Use a normal dock when ... |
|---|---|
| the tool needs the whole middle of the editor | the tool is used *next to* the 2D/3D view |
| the user works in it for a long time (like the Script editor) | the user looks at it briefly (like the Animation panel) |
| it's a workspace of its own | it edits the thing that's selected right now |

In this fork, our data editors are **docks** on purpose (they edit the selected file while you keep the scene open). A new tab should be rare: each tab is always visible at the top of every project.

## Where the files go

| What | Folder | Example |
|---|---|---|
| Tab + plugin | `editor/<area>/<name>_editor_plugin.h` / `.cpp` | `editor/scene/canvas_item_editor_plugin.*` (2D), `editor/scene/3d/node_3d_editor_plugin.*` (3D), `editor/script/script_editor_plugin.*` (Script), `editor/run/game_view_plugin.*` (Game) |
| In a module | `modules/<name>/editor/` | |
| Registration | `editor/register_editor_types.cpp` or the module's `register_types.cpp` | |
| Tab icon | `editor/icons/<Name>.svg` | `editor/icons/2D.svg`, `editor/icons/Game.svg` |
| Shortcut | `editor/editor_node.cpp` (where the `editor/editor_2d` … shortcuts are) | |

Naming is the same as for docks: the tab class is `<Thing>Editor`, the plugin `<Thing>EditorPlugin`, both in `<thing>_editor_plugin.h`/`.cpp`.

## Step by step

### The tab: an EditorDock in the main screen

The **Game** tab is the shortest model, [`game_view_plugin.cpp` (lines 1557–1562)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/run/game_view_plugin.cpp#L1557-L1562):

```cpp
game_dock = memnew(EditorDock);
game_dock->set_name(TTRC("Game"));                  // 1. The text of the tab.
game_dock->set_icon_name("Game");                    // 2. The icon of the tab (editor/icons/Game.svg).
game_dock->set_available_layouts(EditorDock::DOCK_LAYOUT_MAIN_SCREEN); // 3. Only in the main screen.
game_dock->set_default_slot(EditorDock::DOCK_SLOT_MAIN_SCREEN);       // 4. Open there.
game_dock->set_dock_shortcut(ED_GET_SHORTCUT("editor/editor_game"));
```

For your own tab, inherit `EditorDock` (like `CanvasItemEditor` does) and set the same things in the constructor:

```cpp
class LevelEditor : public EditorDock {
	GDCLASS(LevelEditor, EditorDock);

public:
	LevelEditor() {
		set_name(TTRC("Level"));
		set_icon_name("Level"); // editor/icons/Level.svg
		set_default_slot(EditorDock::DOCK_SLOT_MAIN_SCREEN);
		set_available_layouts(EditorDock::DOCK_LAYOUT_MAIN_SCREEN | EditorDock::DOCK_LAYOUT_FLOATING);
		// Build the content: it fills the whole main screen.
		VBoxContainer *content = memnew(VBoxContainer);
		content->set_v_size_flags(Control::SIZE_EXPAND_FILL);
		add_child(content);
	}
};
```

- `DOCK_LAYOUT_MAIN_SCREEN` alone: the tab can only live in the middle. Add `DOCK_LAYOUT_FLOATING` to let the user pull it into its own window (2D and 3D allow that).
- `set_allow_switch_screen(true)`: when the user selects a node that **another** tab handles (a `Node2D` → 2D), the editor may switch away from your tab. Leave it `false` (default) if your tab should stay in front while the user clicks around, like the Script editor does by default.

### The plugin

The plugin works just like for a dock: create the tab once, add it to the dock manager, and say which objects it handles. Copy the 2D plugin, [`canvas_item_editor_plugin.cpp` (lines 4521–4529 and 4552–4555)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/scene/canvas_item_editor_plugin.cpp#L4521-L4529):

```cpp
bool CanvasItemEditorPlugin::handles(Object *p_object) const {
	return Object::cast_to<CanvasItem>(p_object) != nullptr || Object::cast_to<CanvasLayer>(p_object) != nullptr || Object::cast_to<Window>(p_object) != nullptr;
}

void CanvasItemEditorPlugin::make_visible(bool p_visible) {
	if (p_visible) {
		canvas_item_editor->make_visible(); // Switches the main screen to this tab.
	}
}

CanvasItemEditorPlugin::CanvasItemEditorPlugin() {
	canvas_item_editor = memnew(CanvasItemEditor);
	EditorDockManager::get_singleton()->add_dock(canvas_item_editor);
}
```

If your tab is a workspace that doesn't belong to any object, `handles()` can simply return `false`. The user opens it by clicking the tab or by its shortcut.

### A shortcut (optional)

The built-in tabs have Ctrl+F1 … Ctrl+F4. They are defined in [`editor_node.cpp` (line 9327)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/editor_node.cpp#L9327). For your own tab, define the shortcut right where you use it:

```cpp
set_dock_shortcut(ED_SHORTCUT_AND_COMMAND("editor/editor_level", TTRC("Open Level Workspace")));
```

Leave out the key if you're not sure: an unused shortcut can still be assigned by the user in **Editor Settings > Shortcuts**, and you don't steal a key from someone else.

### Register the plugin

Like any editor plugin, in `editor/register_editor_types.cpp`:

```cpp
#include "editor/level/level_editor_plugin.h"

EditorPlugins::add_by_type<LevelEditorPlugin>();
```

The order of the `add_by_type` calls decides where the tab appears at first. Users can drag tabs to reorder them; the editor layout remembers it.

## Can I do this from GDScript, C# or GDExtension?

Yes, with the same `EditorDock` class, from an [editor plugin](https://docs.godotengine.org/en/latest/tutorials/plugins/editor/making_plugins.html) in your project.

**GDScript**
```gdscript
@tool
extends EditorPlugin

var tab: EditorDock

func _enter_tree() -> void:
	tab = EditorDock.new()
	tab.title = "Level"
	tab.dock_icon = preload("res://addons/level/level.svg")
	tab.default_slot = EditorDock.DOCK_SLOT_MAIN_SCREEN
	tab.available_layouts = EditorDock.DOCK_LAYOUT_MAIN_SCREEN | EditorDock.DOCK_LAYOUT_FLOATING
	tab.add_child(preload("res://addons/level/level_editor.tscn").instantiate())
	add_dock(tab)

func _exit_tree() -> void:
	remove_dock(tab)
	tab.queue_free()
```

**C#**
```csharp
#if TOOLS
using Godot;

[Tool]
public partial class LevelPlugin : EditorPlugin
{
    private EditorDock _tab;

    public override void _EnterTree()
    {
        _tab = new EditorDock();
        _tab.Title = "Level";
        _tab.DefaultSlot = EditorDock.DockSlot.MainScreen;
        _tab.AvailableLayouts = EditorDock.DockLayout.MainScreen | EditorDock.DockLayout.Floating;
        _tab.AddChild(GD.Load<PackedScene>("res://addons/level/level_editor.tscn").Instantiate());
        AddDock(_tab);
    }

    public override void _ExitTree()
    {
        RemoveDock(_tab);
        _tab.QueueFree();
    }
}
#endif
```

**C++ (GDExtension)**: the same `EditorPlugin` subclass with `godot_cpp`, registered at `MODULE_INITIALIZATION_LEVEL_EDITOR` with `GDREGISTER_INTERNAL_CLASS(LevelPlugin);` and `EditorPlugins::add_by_type<LevelPlugin>();`.

In older Godot versions (and older tutorials) you'll see `_has_main_screen()`, `_get_plugin_name()` and `get_editor_main_screen().add_child(...)`. That is the deprecated way; prefer `EditorDock`.

## Checklist and common mistakes

- [ ] Inherits `EditorDock`, with `DOCK_SLOT_MAIN_SCREEN` and `DOCK_LAYOUT_MAIN_SCREEN`.
- [ ] Name and icon set; icon in `editor/icons/`.
- [ ] Plugin adds it with `EditorDockManager::get_singleton()->add_dock()`; `make_visible()` only opens, never closes.
- [ ] Decided on `allow_switch_screen`.
- [ ] Plugin registered.
- [ ] Editor playtest: the tab appears, switching between 2D/3D/Script/Game/yours works, the content fills the whole area, no errors in the Output.

Typical errors:

- *The tab appears as a small dock at the side* → `default_slot` not set to `DOCK_SLOT_MAIN_SCREEN`, or `available_layouts` without `DOCK_LAYOUT_MAIN_SCREEN`.
- *The content is tiny in the corner* → the child control has no `SIZE_EXPAND_FILL` / anchors on full rect.
- *The editor keeps jumping away from my tab when I select nodes* → `allow_switch_screen` is `true`.

See also: [How to add a dock](How-To-Add-A-Dock).
