# How to add icons and theme items

Every new class needs an **icon** for the Scene tree, the Inspector and the "Create New" dialog. A new Control also needs **theme items** (colors, styleboxes, fonts), both for games and for the editor. This page shows where each one goes.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Where the files go](#where-the-files-go)<br>
3\. [Naming](#naming)<br>
4\. [Step 1: Draw the icon](#step-1-draw-the-icon)<br>
5\. [Step 2: Add it to the build](#step-2-add-it-to-the-build)<br>
6\. [Step 3: Know how a class finds its icon](#step-3-know-how-a-class-finds-its-icon)<br>
7\. [Step 4: Use icons in editor code](#step-4-use-icons-in-editor-code)<br>
8\. [Step 5: Give a Control theme items (games)](#step-5-give-a-control-theme-items-games)<br>
9\. [Step 6: Match the editor theme](#step-6-match-the-editor-theme)<br>
10\. [Watch out](#watch-out)<br>
11\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
12\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Draw a 16×16 SVG in the editor's dark-theme colors and save it as `editor/icons/<ClassName>.svg`.
2. Commit it: the `svgo` hook shrinks it. Rebuild; the editor finds it by the class name.
3. In editor code, fetch icons with `get_editor_theme_icon(SNAME("Name"))` in `NOTIFICATION_THEME_CHANGED`.
4. A new Control: bind its theme items, set the defaults in `scene/theme/default_theme.cpp`.
5. Same Control in the editor: copy the look of a similar Control in the editor theme.
6. Document the theme items in the class XML.

## Where the files go
| What | Where |
|---|---|
| Icons of core, scene, editor classes | [`editor/icons/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/icons) |
| Icons of a module | `modules/<module>/icons/`, e.g. [`modules/toml/icons/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules/toml/icons) |
| Dark → light color map | [`editor/themes/editor_color_map.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/themes/editor_color_map.cpp) |
| Editor theme, `EDSCALE` | [`editor/themes/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/themes) |
| Default theme for games | [`scene/theme/default_theme.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/theme/default_theme.cpp) |
| Fork example | `DataTableGrid`: [`scene/gui/data_table_grid.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/gui/data_table_grid.cpp), [`editor/gui/editor_data_table_grid.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/gui/editor_data_table_grid.cpp) |

## Naming
- Icon file = class name, exactly: `SubtitleLabel.svg` for `SubtitleLabel`. The file name becomes the icon name.
- Other editor icons (buttons, docks) get a plain name: `Add`, `Remove`, `Tree`. Reuse Godot's before you draw a new one.
- Theme items: `snake_case`, like Godot's: `font_color`, `font_selected_color`, `guide_color`, `h_separation`.
- The theme type is the class name: `"DataTableGrid"`.

## Step 1: Draw the icon
- 16×16, `width="16" height="16"`, flat shapes, no text.
- Colors come from Godot's palette. Icons are drawn for the **dark** theme; in the light theme the editor swaps each color by this map:
<!-- embed: editor/themes/editor_color_map.cpp#L62-L63 -->
```cpp
// GUI Colors
add_conversion_color_pair("#e0e0e0", "#5a5a5a"); // Common icon color
```
<sub>[`editor/themes/editor_color_map.cpp`, lines 62–63](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/themes/editor_color_map.cpp#L62-L63)</sub>
<!-- /embed -->
<!-- embed: editor/themes/editor_color_map.cpp#L82-L84 -->
```cpp
add_conversion_color_pair("#8eef97", "#2fa139"); // GUI Control
add_conversion_color_pair("#76ad7b", "#64a66a"); // GUI Control Abstract
add_conversion_color_pair("#f0caa0", "#844b0e"); // Editor-only
```
<sub>[`editor/themes/editor_color_map.cpp`, lines 82–84](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/themes/editor_color_map.cpp#L82-L84)</sub>
<!-- /embed -->
- Pick by class kind: `#e0e0e0` for Objects and Resources, `#8eef97` for Controls, `#8da5f3` for 2D nodes, `#fc7f7f` for 3D nodes. A color not in the map stays the same in both themes.
- The fork's `SubtitleLabel` is a Control, so it is green:
<!-- embed: editor/icons/SubtitleLabel.svg -->
```xml
<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16"><path fill="#8eef97" fill-rule="evenodd" d="M3 1.5h10a2 2 0 0 1 2 2v6.5a2 2 0 0 1-2 2H7.5L4 15v-3H3a2 2 0 0 1-2-2V3.5a2 2 0 0 1 2-2zm1 3V6h8V4.5zm0 3V9h5V7.5z"/></svg>
```
<sub>[`editor/icons/SubtitleLabel.svg`, whole file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/icons/SubtitleLabel.svg)</sub>
<!-- /embed -->

## Step 2: Add it to the build
- Drop the file in `editor/icons/`. The build turns every SVG there, and in each module's icons folder, into `editor_icons.gen.h`:
<!-- embed: editor/icons/SCsub#L10-L17 -->
```
# Editor's own icons
icon_sources = Glob("*.svg")

# Module icons
for path in env.module_icons_paths:
    if not os.path.isabs(path):
        icon_sources += Glob(f"#{path}/*.svg")  # Built-in.
    else:
```
<sub>[`editor/icons/SCsub`, lines 10–17](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/icons/SCsub#L10-L17)</sub>
<!-- /embed -->
- A module names its icons folder in `config.py`:
<!-- embed: modules/toml/config.py#L19-L20 -->
```python
def get_icons_path():
    return "icons"
```
<sub>[`modules/toml/config.py`, lines 19–20](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/modules/toml/config.py#L19-L20)</sub>
<!-- /embed -->
- Commit: the `svgo` pre-commit hook minifies the file. Stage it again if it changed.
<!-- embed: .pre-commit-config.yaml#L171-L177 -->
```yaml
- id: svgo
  name: svgo
  language: node
  entry: svgo
  files: \.svg$
  args: [--quiet, --config, misc/utility/svgo.config.mjs]
  additional_dependencies: [svgo@4.0.1]
```
<sub>[`.pre-commit-config.yaml`, lines 171–177](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/.pre-commit-config.yaml#L171-L177)</sub>
<!-- /embed -->

## Step 3: Know how a class finds its icon
- The editor looks up the class name in the `EditorIcons` theme type:
<!-- embed: editor/editor_node.cpp#L6044-L6049 -->
```cpp

// Look up the class name or the fallback name in the editor theme.
// This is only relevant for built-in classes.
if (theme.is_valid()) {
    if (theme->has_icon(p_class, EditorStringName(EditorIcons))) {
        return theme->get_icon(p_class, EditorStringName(EditorIcons));
```
<sub>[`editor/editor_node.cpp`, lines 6044–6049](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/editor_node.cpp#L6044-L6049)</sub>
<!-- /embed -->
- No icon? It walks up to the parent class. So a class without an SVG shows its parent's icon:
<!-- embed: editor/editor_node.cpp#L6068-L6071 -->
```cpp
StringName parent = ClassDB::get_parent_class_nocheck(p_class);
if (parent) {
    // Skip virtual class if `p_skip_fallback_virtual` is true or `p_class` is instantiable.
    return _get_class_or_script_icon(parent, "", "", false, true);
```
<sub>[`editor/editor_node.cpp`, lines 6068–6071](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/editor_node.cpp#L6068-L6071)</sub>
<!-- /embed -->

## Step 4: Use icons in editor code
- Docks name their icon once, in the constructor:
<!-- embed: editor/data/data_tree_editor.cpp#L919 -->
```cpp
set_icon_name("Tree");
```
<sub>[`editor/data/data_tree_editor.cpp`, line 919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/data/data_tree_editor.cpp#L919)</sub>
<!-- /embed -->
- Buttons fetch theirs in `NOTIFICATION_THEME_CHANGED`, never in the constructor. The theme can change at runtime (light/dark, accent, scale):
<!-- embed: editor/data/data_tree_editor.cpp#L865-L870 -->
```cpp
} else if (p_what == NOTIFICATION_THEME_CHANGED) {
    add_button->set_button_icon(get_editor_theme_icon(SNAME("Add")));
    remove_button->set_button_icon(get_editor_theme_icon(SNAME("Remove")));
    undo_button->set_button_icon(get_editor_theme_icon(SNAME("UndoRedo")));
    redo_button->set_button_icon(get_editor_theme_icon(SNAME("Redo")));
    save_button->set_button_icon(get_editor_theme_icon(SNAME("Save")));
```
<sub>[`editor/data/data_tree_editor.cpp`, lines 865–870](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/data/data_tree_editor.cpp#L865-L870)</sub>
<!-- /embed -->
- Sizes in editor code scale with `EDSCALE` (the editor's display scale):
<!-- embed: editor/themes/editor_scale.h#L41-L43 -->
```cpp
#define EDSCALE (EditorScale::get_scale())

#define EDSCALE_RND(m_value) (Math::round((m_value) * EDSCALE))
```
<sub>[`editor/themes/editor_scale.h`, lines 41–43](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/themes/editor_scale.h#L41-L43)</sub>
<!-- /embed -->
<!-- embed: editor/data/data_tree_editor.cpp#L930 -->
```cpp
side_bar->set_custom_minimum_size(Size2(160, 0) * EDSCALE);
```
<sub>[`editor/data/data_tree_editor.cpp`, line 930](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/data/data_tree_editor.cpp#L930)</sub>
<!-- /embed -->

## Step 5: Give a Control theme items (games)
- Keep the values in a `theme_cache` struct and bind each item. The Control reads `theme_cache.font_color`, never a hard-coded color.
<!-- embed: scene/gui/data_table_grid.cpp#L2247-L2251 -->
```cpp
BIND_THEME_ITEM(Theme::DATA_TYPE_COLOR, DataTableGrid, font_color);
BIND_THEME_ITEM(Theme::DATA_TYPE_COLOR, DataTableGrid, font_selected_color);
BIND_THEME_ITEM(Theme::DATA_TYPE_COLOR, DataTableGrid, font_disabled_color);
BIND_THEME_ITEM(Theme::DATA_TYPE_COLOR, DataTableGrid, title_button_color);
BIND_THEME_ITEM(Theme::DATA_TYPE_COLOR, DataTableGrid, guide_color);
```
<sub>[`scene/gui/data_table_grid.cpp`, lines 2247–2251](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/gui/data_table_grid.cpp#L2247-L2251)</sub>
<!-- /embed -->
- Set the default for games in `fill_default_theme()`. Copy a similar Control (here: `Tree`) and scale sizes with `scale`:
<!-- embed: scene/theme/default_theme.cpp#L969-L975 -->
```cpp
// DataTableGrid (fork, #479): the look of Tree.

theme->set_stylebox(SceneStringName(panel), "DataTableGrid", make_flat_stylebox(style_normal_color, 4, 4, 4, 5));
theme->set_stylebox("focus", "DataTableGrid", focus);
theme->set_stylebox("title_button_normal", "DataTableGrid", make_flat_stylebox(style_pressed_color, 4, 4, 4, 4));
theme->set_stylebox("hovered", "DataTableGrid", make_flat_stylebox(Color(1, 1, 1, 0.07)));
theme->set_stylebox("selected", "DataTableGrid", make_flat_stylebox(style_selected_color));
```
<sub>[`scene/theme/default_theme.cpp`, lines 969–975](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/theme/default_theme.cpp#L969-L975)</sub>
<!-- /embed -->
- Document every item in `<theme_items>` of the class XML ([How-To-Update-Documentation](How-To-Update-Documentation)).

## Step 6: Match the editor theme
- The editor has its own theme. Without entries there, your Control looks like the game default inside the editor.
- The fork copies `Tree`'s items, so `DataTableGrid` follows the editor's style, light or dark, classic or modern:
<!-- embed: editor/gui/editor_data_table_grid.cpp#L250-L260 -->
```cpp
void EditorDataTableGrid::populate_editor_theme(const Ref<Theme> &p_theme) {
    const StringName tree = SNAME("Tree");
    const StringName grid = SNAME("DataTableGrid");
    for (const char *style_name : { "panel", "focus", "title_button_normal", "hovered", "selected", "selected_focus", "cursor", "cursor_unfocused" }) {
        p_theme->set_stylebox(style_name, grid, p_theme->get_stylebox(style_name, tree));
    }
    p_theme->set_stylebox("title_type_chip", grid, p_theme->get_stylebox("hovered", tree));
    for (const char *color_name : { "font_color", "font_selected_color", "font_disabled_color", "title_button_color", "guide_color" }) {
        p_theme->set_color(color_name, grid, p_theme->get_color(color_name, tree));
    }
    for (const char *font_name : { "font", "title_button_font" }) {
```
<sub>[`editor/gui/editor_data_table_grid.cpp`, lines 250–260](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/cb3ad56ea71ccbcd8e6c737f7edc13c4fb270338/editor/gui/editor_data_table_grid.cpp#L250-L260)</sub>
<!-- /embed -->
- Godot's theme file gets one call with a `// Fork:` comment, nothing more:
<!-- embed: editor/themes/editor_theme_manager.cpp#L236 -->
```cpp
EditorDataTableGrid::populate_editor_theme(theme); // Fork: DataTableGrid looks like Tree (#479).
```
<sub>[`editor/themes/editor_theme_manager.cpp`, line 236](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/themes/editor_theme_manager.cpp#L236)</sub>
<!-- /embed -->

## Watch out
- Icon shows the parent's icon → file name doesn't match the class name, or the editor wasn't rebuilt.
- Icon is hard to see in the light theme → a light color that is not in the map stays light; use `#e0e0e0`.
- Button icon wrong after a theme switch → icon set in the constructor instead of `NOTIFICATION_THEME_CHANGED`.
- Control looks right in a game but not in the editor → no editor theme entries (Step 6).
- Tiny UI on a high-DPI screen → a pixel size without `* EDSCALE`.
- Godot's own files: one line with `// Fork:`, all the rest in our files. See [How-To-Sync-With-Godot](How-To-Sync-With-Godot).

## From GDScript, C# or GDExtension?
- GDScript: `@icon("res://icons/my_node.svg")` above `class_name`.
- C#: `[Icon("res://icons/MyNode.svg")]` on the class, next to `[GlobalClass]`.
- GDExtension: an `[icons]` section in the `.gdextension` file, `MyNode = "res://icons/my_node.svg"`.
- Theme items from scripts: `get_theme_color("font_color", "MyControl")` and a `Theme` resource; `theme_type_variation` for variants.

## Checklist
- [ ] `<ClassName>.svg`, 16×16, colors from the map, `svgo` passed.
- [ ] Module icons in `modules/<module>/icons/`, named in `config.py`.
- [ ] Editor icons fetched in `NOTIFICATION_THEME_CHANGED`, sizes `* EDSCALE`.
- [ ] Control theme items bound and read from `theme_cache`.
- [ ] Defaults in `default_theme.cpp`; editor look in the editor theme.
- [ ] `<theme_items>` documented, `--doctool` clean.
- [ ] Checked in the dark and the light editor theme.

See also: [How-To-Add-A-GUI-Control](How-To-Add-A-GUI-Control), [How-To-Add-A-Dock](How-To-Add-A-Dock), [How-To-Nodes-And-Resources](How-To-Nodes-And-Resources)
