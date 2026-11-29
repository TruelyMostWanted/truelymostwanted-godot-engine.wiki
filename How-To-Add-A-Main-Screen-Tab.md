# How to add a main screen tab

The **main screen** is the big middle area of the editor with the tabs **2D**, **3D**, **Script**, **Game** and **AssetLib**. This page adds your own tab there, for a tool that needs a lot of room (level editor, graph editor, big table).

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [How it works](#how-it-works)<br>
3\. [Tab or dock?](#tab-or-dock)<br>
4\. [Where the files go](#where-the-files-go)<br>
5\. [Step 1: The tab](#step-1-the-tab)<br>
6\. [Step 2: The plugin](#step-2-the-plugin)<br>
7\. [Step 3: A shortcut (optional)](#step-3-a-shortcut-optional)<br>
8\. [Step 4: Register the plugin](#step-4-register-the-plugin)<br>
9\. [Watch out](#watch-out)<br>
10\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
11\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Decide: tab or normal dock.
2. Inherit `EditorDock`, set slot `DOCK_SLOT_MAIN_SCREEN` and layout `DOCK_LAYOUT_MAIN_SCREEN`.
3. Write the plugin and add the tab with `EditorDockManager::add_dock()`.
4. Optional: a shortcut.
5. Register the plugin.

## How it works
- **A main screen tab is just a dock.** In 4.8 the tabs 2D, 3D, Script and Game are `EditorDock`s in the slot `DOCK_SLOT_MAIN_SCREEN`.
- Everything from [How to add a dock](How-To-Add-A-Dock) applies. You only change slot and layouts.
- The old way (`has_main_screen()` + `get_editor_main_screen()`) still works but is **deprecated**. Do not use it.

<!-- embed: editor/scene/canvas_item_editor_plugin.cpp#L3927-L3933 -->
```cpp
CanvasItemEditor::CanvasItemEditor() {
    set_name(TTRC("2D"));
    set_icon_name("2D");
    set_available_layouts(EditorDock::DOCK_LAYOUT_MAIN_SCREEN | EditorDock::DOCK_LAYOUT_FLOATING);
    set_default_slot(EditorDock::DOCK_SLOT_MAIN_SCREEN);
    set_dock_shortcut(ED_GET_SHORTCUT("editor/editor_2d"));
    set_allow_switch_screen(true);
```
<sub>[`editor/scene/canvas_item_editor_plugin.cpp`, lines 3927–3933](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/scene/canvas_item_editor_plugin.cpp#L3927-L3933)</sub>
<!-- /embed -->

## Tab or dock?
| Main screen tab | Normal dock |
|---|---|
| Needs the whole middle | Used *next to* the 2D/3D view |
| Long work (like Script) | Brief look (like Animation) |
| A workspace of its own | Edits what is selected now |

- Our data editors are **docks** on purpose. A new tab should be rare: it shows in every project.

## Where the files go
| What | Where |
|---|---|
| Tab + plugin | `editor/<area>/<name>_editor_plugin.h` / `.cpp`, e.g. [`editor/scene/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/scene) (2D, 3D), [`editor/script/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/script), [`editor/run/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/run) (Game) |
| In a module | [`modules/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules) `<name>/editor/` |
| Registration | [`editor/register_editor_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/register_editor_types.cpp) or the module's `register_types.cpp` |
| Tab icon | [`editor/icons/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/icons) `<Name>.svg` |
| Built-in shortcuts | [`editor/editor_node.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/editor_node.cpp) |

- Naming as for docks: `<Thing>Editor` (tab), `<Thing>EditorPlugin`, both in `<thing>_editor_plugin.h` / `.cpp`.

## Step 1: The tab
- The **Game** tab is the shortest model.

<!-- embed: editor/run/game_view_plugin.cpp#L1557-L1562 -->
```cpp
game_dock = memnew(EditorDock);
game_dock->set_name(TTRC("Game"));
game_dock->set_icon_name("Game");
game_dock->set_available_layouts(EditorDock::DOCK_LAYOUT_MAIN_SCREEN);
game_dock->set_default_slot(EditorDock::DOCK_SLOT_MAIN_SCREEN);
game_dock->set_dock_shortcut(ED_GET_SHORTCUT("editor/editor_game"));
```
<sub>[`editor/run/game_view_plugin.cpp`, lines 1557–1562](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/run/game_view_plugin.cpp#L1557-L1562)</sub>
<!-- /embed -->

- For your own tab inherit `EditorDock` (like `CanvasItemEditor`) and set the same in the constructor. Made-up example:

```cpp
LevelEditor() {
	set_name(TTRC("Level"));
	set_icon_name("Level"); // editor/icons/Level.svg
	set_default_slot(EditorDock::DOCK_SLOT_MAIN_SCREEN);
	set_available_layouts(EditorDock::DOCK_LAYOUT_MAIN_SCREEN | EditorDock::DOCK_LAYOUT_FLOATING);
}
```

- `DOCK_LAYOUT_MAIN_SCREEN` alone: the tab stays in the middle. Add `FLOATING` to let users pull it into a window.
- `set_allow_switch_screen(true)`: selecting a node another tab handles (`Node2D` → 2D) may switch away from yours. Default `false` keeps your tab in front.

## Step 2: The plugin
- Create the tab once, add it to the dock manager, say what it handles. Model: the 2D plugin.

<!-- embed: editor/scene/canvas_item_editor_plugin.cpp#L4521-L4529 -->
```cpp
bool CanvasItemEditorPlugin::handles(Object *p_object) const {
    return Object::cast_to<CanvasItem>(p_object) != nullptr || Object::cast_to<CanvasLayer>(p_object) != nullptr || Object::cast_to<Window>(p_object) != nullptr;
}

void CanvasItemEditorPlugin::make_visible(bool p_visible) {
    if (p_visible) {
        canvas_item_editor->make_visible();
    }
}
```
<sub>[`editor/scene/canvas_item_editor_plugin.cpp`, lines 4521–4529](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/scene/canvas_item_editor_plugin.cpp#L4521-L4529)</sub>
<!-- /embed -->

<!-- embed: editor/scene/canvas_item_editor_plugin.cpp#L4552-L4555 -->
```cpp
CanvasItemEditorPlugin::CanvasItemEditorPlugin() {
    canvas_item_editor = memnew(CanvasItemEditor);
    EditorDockManager::get_singleton()->add_dock(canvas_item_editor);
}
```
<sub>[`editor/scene/canvas_item_editor_plugin.cpp`, lines 4552–4555](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/scene/canvas_item_editor_plugin.cpp#L4552-L4555)</sub>
<!-- /embed -->

- A workspace tied to no object: `handles()` returns `false`. The user opens it by tab or shortcut.

## Step 3: A shortcut (optional)
- Built-in tabs use Ctrl+F1 … F4, defined in `editor_node.cpp`.

<!-- embed: editor/editor_node.cpp#L9327 -->
```cpp
ED_SHORTCUT_AND_COMMAND("editor/editor_2d", TTRC("Open 2D Workspace"), KeyModifierMask::CTRL | Key::F1);
```
<sub>[`editor/editor_node.cpp`, line 9327](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/editor_node.cpp#L9327)</sub>
<!-- /embed -->

- For your tab define it where you use it, ideally without a key (the user binds it in **Editor Settings > Shortcuts**, nobody loses a key):

```cpp
set_dock_shortcut(ED_SHORTCUT_AND_COMMAND("editor/editor_level", TTRC("Open Level Workspace")));
```

## Step 4: Register the plugin
- `EditorPlugins::add_by_type<LevelEditorPlugin>();` plus the include in `register_editor_types.cpp`.
- The order of `add_by_type` calls sets the first tab order. Users can drag tabs; the layout remembers it.

## Watch out
- *Tab shows as a small side dock* → `default_slot` is not `DOCK_SLOT_MAIN_SCREEN`, or `available_layouts` lacks `DOCK_LAYOUT_MAIN_SCREEN`.
- *Content tiny in a corner* → child control lacks `SIZE_EXPAND_FILL` or full-rect anchors.
- *Editor jumps away from my tab on selection* → `allow_switch_screen` is `true`.
- `make_visible()` only opens, never closes.

## From GDScript, C# or GDExtension?
Yes, with the same `EditorDock`, from an [editor plugin](https://docs.godotengine.org/en/latest/tutorials/plugins/editor/making_plugins.html) in your project.

- **GDScript:** `EditorDock.new()`, `default_slot = EditorDock.DOCK_SLOT_MAIN_SCREEN`, `available_layouts`, `add_dock(tab)`.
- **C#:** `EditorDock.DockSlot.MainScreen`, `EditorDock.DockLayout.MainScreen | Floating`, `AddDock(_tab)`; `[Tool]`, `partial`.
- **C++ (GDExtension):** `EditorPlugin` subclass with `godot_cpp`, `GDREGISTER_INTERNAL_CLASS` at `MODULE_INITIALIZATION_LEVEL_EDITOR`, `EditorPlugins::add_by_type<>()`.
- Old tutorials show `_has_main_screen()`: deprecated, prefer `EditorDock`.

```gdscript
@tool
extends EditorPlugin

var tab: EditorDock

func _enter_tree() -> void:
	tab = EditorDock.new()
	tab.title = "Level"
	tab.default_slot = EditorDock.DOCK_SLOT_MAIN_SCREEN
	tab.available_layouts = EditorDock.DOCK_LAYOUT_MAIN_SCREEN | EditorDock.DOCK_LAYOUT_FLOATING
	add_dock(tab)

func _exit_tree() -> void:
	remove_dock(tab)
	tab.queue_free()
```

## Checklist
- [ ] Inherits `EditorDock`, `DOCK_SLOT_MAIN_SCREEN`, `DOCK_LAYOUT_MAIN_SCREEN`.
- [ ] Name and icon set; icon in `editor/icons/`.
- [ ] Plugin adds it with `EditorDockManager::get_singleton()->add_dock()`.
- [ ] Decided on `allow_switch_screen`.
- [ ] Plugin registered.
- [ ] Playtest: tab appears, switching 2D/3D/Script/Game/yours works, content fills the area, no errors in Output.

See also: [How to add a dock](How-To-Add-A-Dock).
