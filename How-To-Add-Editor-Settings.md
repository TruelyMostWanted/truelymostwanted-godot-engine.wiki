# How to add an Editor Setting or a shortcut

**Editor Settings** (Editor > Editor Settings) are personal preferences of the person using the editor. They apply to **every** project. Shortcuts live there too. This page adds a setting, a shortcut, and small per-project editor state ("snap was on").

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Which kind do I need?](#which-kind-do-i-need)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Naming](#naming)<br>
5\. [Step 1: Define an Editor Setting](#step-1-define-an-editor-setting)<br>
6\. [Step 2: Read it and react to changes](#step-2-read-it-and-react-to-changes)<br>
7\. [Step 3: Document it](#step-3-document-it)<br>
8\. [Step 4: A shortcut](#step-4-a-shortcut)<br>
9\. [Step 5: Per-project editor state](#step-5-per-project-editor-state)<br>
10\. [Watch out](#watch-out)<br>
11\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
12\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Pick the kind: Editor Setting, shortcut, or project metadata.
2. Define the setting in `_load_defaults()` with `EDITOR_SETTING`.
3. Read it with `EDITOR_GET`; react to `NOTIFICATION_EDITOR_SETTINGS_CHANGED`.
4. Document it in `doc/classes/EditorSettings.xml`.
5. Shortcuts: `ED_SHORTCUT` to define, `ED_IS_SHORTCUT` to check.
6. Per-project UI state: `set_project_metadata()`.

## Which kind do I need?
| You store | Use | Saved in | Example |
|---|---|---|---|
| how **the game** behaves for the whole team | **Project Setting** ([how-to](How-To-Add-Project-Settings)) | `project.godot` | `audio/general/read_file_tags` |
| how **the editor** behaves for **me**, in every project | **Editor Setting** | user's editor settings file | `text_editor/data_files/live_parse_max_size_mb` |
| a **key** for an editor action | **Shortcut** (a special Editor Setting) | same | `subtitles_dock/play_pause` |
| UI state of **one project** for **me** | **Project metadata** | `.godot/editor/project_metadata.cfg` (not committed) | `subtitles_dock` / `snap` |

## Where the files go
| What | Where |
|---|---|
| Settings in the dialog | `EditorSettings::_load_defaults()` in [`editor/settings/editor_settings.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/settings/editor_settings.cpp), in the block of their area |
| Settings of one class | `EDITOR_DEF(...)` in that class, e.g. [`editor/docks/scene_tree_dock.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/docks/scene_tree_dock.cpp) |
| Shortcuts | constructor of the dock or plugin, e.g. [`editor/audio/subtitles_dock.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/audio/subtitles_dock.cpp) |
| Global shortcuts (2D, 3D…) | [`editor/editor_node.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/editor_node.cpp) |
| Docs | [`doc/classes/EditorSettings.xml`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/doc/classes/EditorSettings.xml) |
| The macros | [`editor/settings/editor_settings.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/settings/editor_settings.h) |

- Settings visible in the dialog belong in `_load_defaults()`. Only there they exist from the start.

## Naming
- `area/group/name`, `snake_case`. Areas are the tabs of the dialog: `interface/`, `text_editor/`, `editors/`, `filesystem/`, `run/`, `network/`, `docks/`.
- Shortcuts: `<context>/<action>` (`subtitles_dock/play_pause`, `data_table_grid/find`).
- A name starting with `_` is saved but **hidden**. Use it for internal state only.

## Step 1: Define an Editor Setting
- In `_load_defaults()` use `EDITOR_SETTING(type, hint, name, default, hint_string)`. The fork added two:

<!-- embed: editor/settings/editor_settings.cpp#L897-L899 -->
```cpp
// Live errors of data files (JSON, INI, CSV, XML, TOML, YAML): size caps in MiB.
EDITOR_SETTING(Variant::INT, PROPERTY_HINT_RANGE, "text_editor/data_files/live_parse_max_size_mb", 10, "0,1024,1,or_greater")
EDITOR_SETTING(Variant::INT, PROPERTY_HINT_RANGE, "text_editor/data_files/schema_validation_max_size_mb", 2, "0,1024,1,or_greater")
```
<sub>[`editor/settings/editor_settings.cpp`, lines 897–899](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/settings/editor_settings.cpp#L897-L899)</sub>
<!-- /embed -->

| Macro | Use |
|---|---|
| `EDITOR_SETTING` | normal, shown with **Advanced Settings** |
| `EDITOR_SETTING_BASIC` | always shown; settings many people change |
| `EDITOR_SETTING_USAGE` | own usage flags, e.g. `PROPERTY_USAGE_RESTART_IF_CHANGED` |

<!-- embed: editor/settings/editor_settings.cpp#L406-L416 -->
```cpp
#define EDITOR_SETTING(m_type, m_property_hint, m_name, m_default_value, m_hint_string) \
    _initial_set(m_name, m_default_value); \
    hints[m_name] = PropertyInfo(m_type, m_name, m_property_hint, m_hint_string);

#define EDITOR_SETTING_BASIC(m_type, m_property_hint, m_name, m_default_value, m_hint_string) \
    _initial_set(m_name, m_default_value, true); \
    hints[m_name] = PropertyInfo(m_type, m_name, m_property_hint, m_hint_string);

#define EDITOR_SETTING_USAGE(m_type, m_property_hint, m_name, m_default_value, m_hint_string, m_usage) \
    _initial_set(m_name, m_default_value); \
    hints[m_name] = PropertyInfo(m_type, m_name, m_property_hint, m_hint_string, m_usage);
```
<sub>[`editor/settings/editor_settings.cpp`, lines 406–416](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/settings/editor_settings.cpp#L406-L416)</sub>
<!-- /embed -->

- Hints as everywhere: `RANGE`, `ENUM` (drop-down), `FILE` / `DIR`.

<!-- embed: editor/settings/editor_settings.cpp#L487 -->
```cpp
EDITOR_SETTING_BASIC(Variant::INT, PROPERTY_HINT_ENUM, "interface/editor/docks/dock_tab_style", DockTabContainer::TabStyle::TEXT_ONLY, dock_tab_style_hint)
```
<sub>[`editor/settings/editor_settings.cpp`, line 487](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/settings/editor_settings.cpp#L487)</sub>
<!-- /embed -->

- Outside `_load_defaults()`, `EDITOR_DEF`, `EDITOR_DEF_RST` (restart) and `EDITOR_DEF_BASIC` define the setting if missing and return its value. Add a hint with `EditorSettings::get_singleton()->add_property_hint(PropertyInfo(...))`.

<!-- embed: editor/settings/editor_settings.h#L227-L229 -->
```cpp
#define EDITOR_DEF(m_var, m_val) _EDITOR_DEF(m_var, Variant(m_val))
#define EDITOR_DEF_RST(m_var, m_val) _EDITOR_DEF(m_var, Variant(m_val), true)
#define EDITOR_DEF_BASIC(m_var, m_val) _EDITOR_DEF(m_var, Variant(m_val), false, true)
```
<sub>[`editor/settings/editor_settings.h`, lines 227–229](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/settings/editor_settings.h#L227-L229)</sub>
<!-- /embed -->

## Step 2: Read it and react to changes
- Read with `EDITOR_GET("name")`.

<!-- embed: editor/script/text_editor.cpp#L64 -->
```cpp
if (text.length() > int64_t(EDITOR_GET("text_editor/data_files/live_parse_max_size_mb")) * mib) {
```
<sub>[`editor/script/text_editor.cpp`, line 64](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/script/text_editor.cpp#L64)</sub>
<!-- /embed -->

- Read once in a constructor? Then listen for `NOTIFICATION_EDITOR_SETTINGS_CHANGED` and check *your* group:

<!-- embed: editor/animation/animation_bezier_editor.cpp#L262-L267 -->
```cpp
void AnimationBezierTrackEdit::_notification(int p_what) {
    switch (p_what) {
        case EditorSettings::NOTIFICATION_EDITOR_SETTINGS_CHANGED: {
            if (EditorSettings::get_singleton()->check_changed_settings_in_group("editors/panning")) {
                panner->setup((ViewPanner::ControlScheme)EDITOR_GET("editors/panning/animation_editors_panning_scheme").operator int(), ED_GET_SHORTCUT("canvas_item_editor/pan_view"), bool(EDITOR_GET("editors/panning/simple_panning")));
                panner->setup_warped_panning(this, EDITOR_GET("editors/panning/warped_mouse_panning"));
```
<sub>[`editor/animation/animation_bezier_editor.cpp`, lines 262–267](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/animation/animation_bezier_editor.cpp#L262-L267)</sub>
<!-- /embed -->

## Step 3: Document it
- Every visible setting needs an entry in `EditorSettings.xml`. It is the tooltip.
- Run `--doctool`; `git status` must be clean ([How to test and check](How-To-Test-And-Check)).

<!-- embed: doc/classes/EditorSettings.xml#L1633-L1635 -->
```xml
<member name="text_editor/data_files/live_parse_max_size_mb" type="int" setter="" getter="">
    The largest data file (JSON, INI, CSV, XML, TOML, YAML), in MiB, that the script editor parses while typing to show parse errors and schema issues. Larger files are only parsed when saved.
</member>
```
<sub>[`doc/classes/EditorSettings.xml`, lines 1633–1635](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/doc/classes/EditorSettings.xml#L1633-L1635)</sub>
<!-- /embed -->

## Step 4: A shortcut
Users can rebind it in **Editor Settings > Shortcuts**. You never compare keys yourself.

- **Define** once in the constructor of the dock or plugin:

<!-- embed: editor/audio/subtitles_dock.cpp#L1661-L1664 -->
```cpp
ED_SHORTCUT_ARRAY("subtitles_dock/play_pause", TTRC("Play/Pause"), { int32_t(Key::SPACE), int32_t(Key::K) });
ED_SHORTCUT("subtitles_dock/spot_start", TTRC("Set Segment Start at Playhead"), Key::I);
ED_SHORTCUT("subtitles_dock/spot_end", TTRC("Set Segment End at Playhead"), Key::O);
ED_SHORTCUT("subtitles_dock/back", TTRC("Back 1 Second"), Key::J);
```
<sub>[`editor/audio/subtitles_dock.cpp`, lines 1661–1664](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/audio/subtitles_dock.cpp#L1661-L1664)</sub>
<!-- /embed -->

| Function | Use |
|---|---|
| `ED_SHORTCUT(path, name, key)` | one key combination |
| `ED_SHORTCUT_ARRAY(path, name, {keys})` | several alternatives |
| `ED_SHORTCUT_OVERRIDE(path, "macos", key)` | another default on one platform |
| `ED_SHORTCUT_AND_COMMAND(path, name, key)` | also in the **Command Palette** ([`editor_command_palette.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/settings/editor_command_palette.h)) |
| `ED_GET_SHORTCUT(path)` | fetch it for a menu item or button |

- The name is translatable (`TTRC`), the path is not. Use `CMD_OR_CTRL`, not `CTRL`, so macOS gets Cmd.
- **Check** it in the input handler, only while your dock has focus and no text field is active, or `S` in the script editor would split a subtitle:

<!-- embed: editor/audio/subtitles_dock.cpp#L1489-L1494 -->
```cpp
const Control *focus = get_viewport()->gui_get_focus_owner();
if (focus == nullptr || !is_ancestor_of(focus) || Object::cast_to<LineEdit>(focus) || Object::cast_to<TextEdit>(focus) || tree->is_editing()) {
    return;
}
if (ED_IS_SHORTCUT("subtitles_dock/play_pause", p_event)) {
    _play_pause();
```
<sub>[`editor/audio/subtitles_dock.cpp`, lines 1489–1494](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/audio/subtitles_dock.cpp#L1489-L1494)</sub>
<!-- /embed -->

- **Show** it in menus so people find it. Buttons get it via `set_shortcut()`.

<!-- embed: editor/audio/subtitles_dock.cpp#L1863 -->
```cpp
context_menu->add_shortcut(ED_GET_SHORTCUT("subtitles_dock/spot_start"), TIMING_SET_START);
```
<sub>[`editor/audio/subtitles_dock.cpp`, line 1863](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/audio/subtitles_dock.cpp#L1863)</sub>
<!-- /embed -->

- Single letters are fine *inside* a focused dock. Global shortcuts need modifiers and must not collide with Godot's. In doubt, define it **without a key**.

## Step 5: Per-project editor state
- Not a Project Setting (the team does not want it in `project.godot`), not an Editor Setting (differs per project): **project metadata**.
- `set_project_metadata(section, key, value)` / `get_project_metadata(section, key, default)`. Section = your dock's name.

<!-- embed: editor/audio/subtitles_dock.cpp#L905-L910 -->
```cpp
case TIMING_SNAP: {
    snap = !snap;
    PopupMenu *popup = timing_menu->get_popup();
    popup->set_item_checked(popup->get_item_index(TIMING_SNAP), snap);
    EditorSettings::get_singleton()->set_project_metadata("subtitles_dock", "snap", snap);
} break;
```
<sub>[`editor/audio/subtitles_dock.cpp`, lines 905–910](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/audio/subtitles_dock.cpp#L905-L910)</sub>
<!-- /embed -->

<!-- embed: editor/audio/subtitles_dock.cpp#L1671 -->
```cpp
snap = EditorSettings::get_singleton()->get_project_metadata("subtitles_dock", "snap", true);
```
<sub>[`editor/audio/subtitles_dock.cpp`, line 1671](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/audio/subtitles_dock.cpp#L1671)</sub>
<!-- /embed -->

## Watch out
- *Setting not in the dialog* → defined by `EDITOR_DEF` in a class not created yet, or it is advanced (turn on **Advanced Settings**), or the name starts with `_`.
- *Change applies only after restart* → read once, no `NOTIFICATION_EDITOR_SETTINGS_CHANGED`.
- *Shortcut fires while typing elsewhere* → no focus check.
- *Teammates get my UI state* → saved as a Project Setting instead of metadata.

## From GDScript, C# or GDExtension?
Yes, via `EditorInterface.get_editor_settings()` in an [editor plugin](https://docs.godotengine.org/en/latest/tutorials/plugins/editor/making_plugins.html). Three calls replace `EDITOR_SETTING`.

- **GDScript / C#:** `set_setting()` (if missing), `set_initial_value()`, `add_property_info()`; react via the `settings_changed` signal; per project `set_project_metadata()`.
- **Shortcuts:** a `Shortcut` resource with an `InputEventKey`, checked with `shortcut.matches_event(event)` in `_shortcut_input()`. `ED_SHORTCUT` is engine-only.
- **C++ (GDExtension):** same calls on `EditorInterface::get_singleton()->get_editor_settings()`. The macros are engine-only.

```gdscript
@tool
extends EditorPlugin

const MAX_ROWS := "my_plugin/tables/max_rows"

func _enter_tree() -> void:
	var settings := EditorInterface.get_editor_settings()
	if not settings.has_setting(MAX_ROWS):
		settings.set_setting(MAX_ROWS, 1000)
	settings.set_initial_value(MAX_ROWS, 1000, false)
	settings.add_property_info({"name": MAX_ROWS, "type": TYPE_INT, "hint": PROPERTY_HINT_RANGE, "hint_string": "10,100000,10"})
```

## Checklist
- [ ] Right kind: Editor Setting, Project Setting, or project metadata.
- [ ] Name `area/group/name` in an existing area; `_` only for hidden state.
- [ ] Defined in `_load_defaults()` with a hint.
- [ ] Read with `EDITOR_GET`; reacts to `NOTIFICATION_EDITOR_SETTINGS_CHANGED` if read once.
- [ ] `EditorSettings.xml` entry; `--doctool` clean.
- [ ] Shortcuts: `<context>/<action>`, translatable name, `CMD_OR_CTRL`, macOS override if needed, focus check, shown in menus.
- [ ] Metadata section named after the dock.

See also: [How to add a Project Setting](How-To-Add-Project-Settings), [How to add a dock](How-To-Add-A-Dock).
