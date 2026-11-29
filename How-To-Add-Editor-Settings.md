# How to add an Editor Setting or a shortcut

**Editor Settings** (Editor > Editor Settings) are personal preferences of the person who uses the editor: theme, font size, how the script editor behaves. They are saved in the user's editor data folder and apply to **every** project. This page shows how to add one, how to add a **keyboard shortcut** (they live in the Editor Settings too), and where to keep small per-project editor state like "the snap button was on".

Code links point to a fixed commit, so the line numbers stay correct even when the files change later.

<!-- toc -->
**Contents**

1\. [Which kind of setting do I need?](#which-kind-of-setting-do-i-need)<br>
2\. [Where the files go](#where-the-files-go)<br>
3\. [How to name a setting](#how-to-name-a-setting)<br>
4\. [Step by step: an Editor Setting](#step-by-step-an-editor-setting)<br>
&emsp;4.1\. [Define it](#define-it)<br>
&emsp;4.2\. [Read it, and react when it changes](#read-it-and-react-when-it-changes)<br>
&emsp;4.3\. [Document it](#document-it)<br>
5\. [Step by step: a shortcut](#step-by-step-a-shortcut)<br>
6\. [Per-project editor state: project metadata](#per-project-editor-state-project-metadata)<br>
7\. [Can I do this from GDScript, C# or GDExtension?](#can-i-do-this-from-gdscript-c-or-gdextension)<br>
8\. [Checklist and common mistakes](#checklist-and-common-mistakes)
<!-- /toc -->

## Which kind of setting do I need?

| You want to store ... | Use | Saved in | Example |
|---|---|---|---|
| how **the game** behaves, for everyone who works on the project | **Project Setting** | `project.godot` (in the repository) | `audio/info/read_file_tags` |
| how **the editor** behaves for **me**, in every project | **Editor Setting** | editor settings file of the user | `text_editor/data_files/live_parse_max_size_mb` |
| a **key** that triggers an editor action | **Shortcut** (a special Editor Setting) | same | `subtitles_dock/play_pause` |
| small UI state of **one project** for **me** (a toggle, a split position) | **Project metadata** | `.godot/editor/project_metadata.cfg` (not in the repository) | `subtitles_dock` / `snap` |

Project Settings have their own page: [How to add a Project Setting](How-To-Add-Project-Settings). The macros work almost the same way, so if you know one, you know the other.

## Where the files go

| What | Where | Example |
|---|---|---|
| Editor Settings that appear in the dialog | `EditorSettings::_load_defaults()` in `editor/settings/editor_settings.cpp`, in the block of their area | [lines 897–899](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/settings/editor_settings.cpp#L897-L899) |
| Settings only one class uses | `EDITOR_DEF(...)` in that class, e.g. in its constructor | `editor/docks/scene_tree_dock.cpp` |
| Shortcuts | constructor of the dock/plugin that uses them | `editor/audio/subtitles_dock.cpp` |
| Global shortcuts (switch to 2D, 3D, …) | `editor/editor_node.cpp` | |
| Documentation | `doc/classes/EditorSettings.xml` | [lines 1633–1638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/doc/classes/EditorSettings.xml#L1633-L1638) |
| The macros | `editor/settings/editor_settings.h` | [lines 227–240](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/settings/editor_settings.h#L227-L240) |

Settings that should be visible in the Editor Settings dialog belong into `_load_defaults()`: only there they exist from the start, so the dialog shows them even before your class was ever created.

## How to name a setting

`area/group/name`, all `snake_case`. The areas are the tabs on the left of the Editor Settings dialog. Use an existing one:

| Area | For |
|---|---|
| `interface/...` | the editor UI in general: language, theme, docks (`interface/editor/docks/...`), Inspector (`interface/inspector/...`) |
| `text_editor/...` | the Script editor and data files (`text_editor/data_files/...`) |
| `editors/...` | the 2D, 3D, animation, … editors (`editors/panning/...`) |
| `filesystem/...`, `run/...`, `network/...`, `docks/...` | as the name says |

Shortcuts use `<context>/<action>`: `subtitles_dock/play_pause`, `bottom_panels/toggle_data_tables_bottom_panel`, `data_grid/find`.

A name that starts with `_` (like `_use_favorites_root_selection`) is saved but **hidden** from the dialog ([`editor_settings.cpp`, line 316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/settings/editor_settings.cpp#L316)). Use that for internal state, not for preferences.

## Step by step: an Editor Setting

### Define it

Inside `_load_defaults()` you use `EDITOR_SETTING(type, hint, name, default, hint_string)`. This fork added two, for the live errors of data files, [`editor_settings.cpp` (lines 897–899)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/settings/editor_settings.cpp#L897-L899):

```cpp
// Live errors of data files (JSON, INI, CSV, XML, TOML, YAML): size caps in MiB.
EDITOR_SETTING(Variant::INT, PROPERTY_HINT_RANGE, "text_editor/data_files/live_parse_max_size_mb", 10, "0,1024,1,or_greater")
EDITOR_SETTING(Variant::INT, PROPERTY_HINT_RANGE, "text_editor/data_files/schema_validation_max_size_mb", 2, "0,1024,1,or_greater")
```

The three variants ([`editor_settings.cpp` (lines 406–416)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/settings/editor_settings.cpp#L406-L416)):

| Macro | Use |
|---|---|
| `EDITOR_SETTING` | normal setting, shown with **Advanced Settings** on |
| `EDITOR_SETTING_BASIC` | always shown; only for settings many people change |
| `EDITOR_SETTING_USAGE` | with your own usage flags, e.g. `PROPERTY_USAGE_RESTART_IF_CHANGED` |

The hints are the same as everywhere: `PROPERTY_HINT_RANGE` for numbers, `PROPERTY_HINT_ENUM` for a drop-down, `PROPERTY_HINT_FILE`/`DIR` for paths. A drop-down, [line 487](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/settings/editor_settings.cpp#L487):

```cpp
const String dock_tab_style_hint = "Text Only,Icon Only,Text and Icon";
EDITOR_SETTING_BASIC(Variant::INT, PROPERTY_HINT_ENUM, "interface/editor/docks/dock_tab_style", DockTabContainer::TabStyle::TEXT_ONLY, dock_tab_style_hint)
```

**Outside of `_load_defaults()`**, in the class that uses it, there are `EDITOR_DEF` macros ([`editor_settings.h` (lines 227–229)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/settings/editor_settings.h#L227-L229)). They define the setting if it doesn't exist yet and return its value:

```cpp
EDITOR_DEF("_use_favorites_root_selection", false);       // normal
EDITOR_DEF_RST("my_area/my_group/my_setting", true);      // needs an editor restart (made-up name)
EDITOR_DEF_BASIC("my_area/my_group/my_other", 1);          // always visible (made-up name)
```

A hint for an `EDITOR_DEF` setting is added separately with `EditorSettings::get_singleton()->add_property_hint(PropertyInfo(...))`.

### Read it, and react when it changes

Read with `EDITOR_GET("name")`. The fork reads the size cap every time a data file is checked, [`editor/script/text_editor.cpp`, line 64](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/script/text_editor.cpp#L64):

```cpp
if (text.length() > int64_t(EDITOR_GET("text_editor/data_files/live_parse_max_size_mb")) * mib) {
```

If you read a setting only once (in a constructor), your control won't notice when the user changes it. Listen for `NOTIFICATION_EDITOR_SETTINGS_CHANGED` and check whether *your* group changed, as the animation editor does, [`animation_bezier_editor.cpp` (lines 262–267)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/animation/animation_bezier_editor.cpp#L262-L267):

```cpp
void AnimationBezierTrackEdit::_notification(int p_what) {
	switch (p_what) {
		case EditorSettings::NOTIFICATION_EDITOR_SETTINGS_CHANGED: {
			if (EditorSettings::get_singleton()->check_changed_settings_in_group("editors/panning")) {
				// read the settings again and apply them
			}
```

### Document it

Every visible Editor Setting needs an entry in `doc/classes/EditorSettings.xml` (it's the tooltip in the dialog). [Lines 1633–1638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/doc/classes/EditorSettings.xml#L1633-L1638):

```xml
<member name="text_editor/data_files/live_parse_max_size_mb" type="int" setter="" getter="">
	The largest data file (JSON, INI, CSV, XML, TOML, YAML), in MiB, that the script editor parses while typing to show parse errors and schema issues. Larger files are only parsed when saved.
</member>
```

Run `--doctool` afterwards; `git status` must be clean (see [How to test and check](How-To-Test-And-Check)).

## Step by step: a shortcut

Shortcuts are Editor Settings too, so users can change them in **Editor Settings > Shortcuts**. You never compare keys yourself; you ask "is this event the shortcut X?".

**1. Define** it once, in the constructor of the dock or plugin, [`subtitles_dock.cpp` (lines 1661–1669)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/audio/subtitles_dock.cpp#L1661-L1669):

```cpp
ED_SHORTCUT_ARRAY("subtitles_dock/play_pause", TTRC("Play/Pause"), { int32_t(Key::SPACE), int32_t(Key::K) }); // Two keys.
ED_SHORTCUT("subtitles_dock/spot_start", TTRC("Set Segment Start at Playhead"), Key::I);
ED_SHORTCUT("subtitles_dock/remove_segment", TTRC("Remove Segment"), Key::KEY_DELETE);
ED_SHORTCUT_OVERRIDE("subtitles_dock/remove_segment", "macos", KeyModifierMask::META | Key::BACKSPACE); // Other key on macOS.
```

| Function | Use |
|---|---|
| `ED_SHORTCUT(path, name, key)` | one key combination |
| `ED_SHORTCUT_ARRAY(path, name, {keys})` | several alternatives |
| `ED_SHORTCUT_OVERRIDE(path, "macos", key)` | a different default on one platform |
| `ED_SHORTCUT_AND_COMMAND(path, name, key)` | also listed in the **Command Palette** (Ctrl+Shift+P); used for dock toggles ([`editor_command_palette.h`, line 104](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/settings/editor_command_palette.h#L104)) |
| `ED_GET_SHORTCUT(path)` | get an existing shortcut, e.g. for a menu item or a button |

The name is translatable (`TTRC`), the path is not. Use `KeyModifierMask::CMD_OR_CTRL` instead of `CTRL`, so it becomes Cmd on macOS.

**2. Check** it in the input handler, [`subtitles_dock.cpp` (lines 1493–1496)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/audio/subtitles_dock.cpp#L1493-L1496):

```cpp
if (ED_IS_SHORTCUT("subtitles_dock/play_pause", p_event)) {
	_play_pause();
} else if (ED_IS_SHORTCUT("subtitles_dock/spot_start", p_event)) {
	_spot(false);
```

Only handle the shortcut when your dock has the focus, and not while the user is typing in a text field. The Subtitles dock checks that right before ([line 1490](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/audio/subtitles_dock.cpp#L1490)). Otherwise pressing `S` in the script editor would split a subtitle.

**3. Show** it in menus, so people can discover it: `popup->add_shortcut(ED_GET_SHORTCUT("subtitles_dock/spot_start"), ID)` ([line 1863](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/audio/subtitles_dock.cpp#L1863)). Buttons get it via `set_shortcut()`; the tooltip then shows the key.

**Pick keys carefully.** Single letters (`I`, `O`, `S`) are fine *inside* a focused dock; global shortcuts need modifiers, and must not collide with Godot's own ones. When in doubt, define the shortcut **without a key**: users can assign one.

## Per-project editor state: project metadata

Some UI state belongs to one project and one person: "snap is on", "the side panel is this wide", "these are my recent folder colors". That's neither a Project Setting (other team members don't want it in `project.godot`) nor an Editor Setting (it differs per project). Use **project metadata**: `set_project_metadata(section, key, value)` and `get_project_metadata(section, key, default)`.

Save when the user changes it, [`subtitles_dock.cpp` (lines 905–910)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/audio/subtitles_dock.cpp#L905-L910):

```cpp
case TIMING_SNAP: {
	snap = !snap;
	PopupMenu *popup = timing_menu->get_popup();
	popup->set_item_checked(popup->get_item_index(TIMING_SNAP), snap);
	EditorSettings::get_singleton()->set_project_metadata("subtitles_dock", "snap", snap);
} break;
```

Load it in the constructor, with a default, [line 1671](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/audio/subtitles_dock.cpp#L1671):

```cpp
snap = EditorSettings::get_singleton()->get_project_metadata("subtitles_dock", "snap", true);
```

Use your dock's name as the section (`subtitles_dock`, `filesystem_dock`), so keys don't collide. The file lives in `.godot/editor/`, which is not committed.

## Can I do this from GDScript, C# or GDExtension?

Yes, through `EditorInterface.get_editor_settings()` in an [editor plugin](https://docs.godotengine.org/en/latest/tutorials/plugins/editor/making_plugins.html). Like with Project Settings, `EDITOR_SETTING` is replaced by a few calls: set the value only if it doesn't exist, set the default, describe the field.

**GDScript**
```gdscript
@tool
extends EditorPlugin

const MAX_ROWS := "my_plugin/tables/max_rows"

func _enter_tree() -> void:
	var settings := EditorInterface.get_editor_settings()
	if not settings.has_setting(MAX_ROWS):
		settings.set_setting(MAX_ROWS, 1000)
	settings.set_initial_value(MAX_ROWS, 1000, false)
	settings.add_property_info({
		"name": MAX_ROWS,
		"type": TYPE_INT,
		"hint": PROPERTY_HINT_RANGE,
		"hint_string": "10,100000,10",
	})
	settings.settings_changed.connect(_on_settings_changed)

func _on_settings_changed() -> void:
	var max_rows: int = EditorInterface.get_editor_settings().get_setting(MAX_ROWS)

# Per project: settings.set_project_metadata("my_plugin", "snap", true)
```

**C#**
```csharp
#if TOOLS
using Godot;

[Tool]
public partial class MyPlugin : EditorPlugin
{
    private const string MaxRows = "my_plugin/tables/max_rows";

    public override void _EnterTree()
    {
        EditorSettings settings = EditorInterface.Singleton.GetEditorSettings();
        if (!settings.HasSetting(MaxRows))
        {
            settings.SetSetting(MaxRows, 1000);
        }
        settings.SetInitialValue(MaxRows, 1000, false);
        settings.AddPropertyInfo(new Godot.Collections.Dictionary
        {
            { "name", MaxRows },
            { "type", (int)Variant.Type.Int },
            { "hint", (int)PropertyHint.Range },
            { "hint_string", "10,100000,10" },
        });
    }
}
#endif
```

**Shortcuts from a script:** create a `Shortcut` resource (with an `InputEventKey`) and check it in `_shortcut_input()` or `_unhandled_key_input()` with `shortcut.matches_event(event)`. The `ED_SHORTCUT` functions themselves are engine-only.

**C++ (GDExtension)**: the same calls on `EditorInterface::get_singleton()->get_editor_settings()` with `godot_cpp`. The `EDITOR_SETTING`/`EDITOR_DEF`/`ED_SHORTCUT` macros are engine-only.

## Checklist and common mistakes

- [ ] Right kind: Editor Setting (personal, all projects) vs Project Setting (the game) vs project metadata (personal, one project).
- [ ] Name `area/group/name` in an existing area; `_` prefix only for hidden internal state.
- [ ] Visible settings defined in `_load_defaults()` with `EDITOR_SETTING`, with a hint.
- [ ] Read with `EDITOR_GET`; react to `NOTIFICATION_EDITOR_SETTINGS_CHANGED` if read only once.
- [ ] Entry in `doc/classes/EditorSettings.xml`; `--doctool` clean.
- [ ] Shortcuts with `ED_SHORTCUT*`, path `<context>/<action>`, translatable name, `CMD_OR_CTRL`, macOS override if needed; only handled while the dock has focus and no text field is active; shown in menus.
- [ ] Project metadata section named after the dock.

Typical errors:

- *My setting doesn't show in the dialog* → defined with `EDITOR_DEF` in a class that wasn't created yet, or it's advanced (turn on **Advanced Settings**), or the name starts with `_`.
- *The change only applies after restarting the editor* → read once in the constructor, no `NOTIFICATION_EDITOR_SETTINGS_CHANGED`.
- *My shortcut fires while typing somewhere else* → missing focus check.
- *Teammates get my UI state* → it was saved as a Project Setting instead of project metadata.

See also: [How to add a Project Setting](How-To-Add-Project-Settings), [How to add a dock](How-To-Add-A-Dock).
