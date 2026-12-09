# How to add a Project Setting

**Project Settings** (Project > Project Settings) are switches a game developer sets once per project; they are saved in `project.godot`. This page adds one in the engine: `bool`, `int`, `float`, `String`, or a drop-down (**enum**).

- Not the same: **Editor Settings** are personal ([How to add an Editor Setting](How-To-Add-Editor-Settings)).
- Not the same: **player settings** (volume, language a player picks) are our [Settings Servers](Settings-Servers).

- Settings of this fork, the two tabs (**Localization**, **Preloads**) and the rename table of 0.3.1: [Project Settings of Truely](Project-Settings-Of-Truely). A renamed setting gets an entry at the end of the table of `ProjectSettingsMigration`.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [How it works](#how-it-works)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Naming](#naming)<br>
5\. [Step 1: Define it](#step-1-define-it)<br>
6\. [Step 2: Read it](#step-2-read-it)<br>
7\. [Step 3: Document it](#step-3-document-it)<br>
8\. [Examples for every type](#examples-for-every-type)<br>
9\. [Basic or advanced, restart, per platform](#basic-or-advanced-restart-per-platform)<br>
10\. [Watch out](#watch-out)<br>
11\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
12\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Pick a name `area/group/name`.
2. Define it with `GLOBAL_DEF` in a function that runs at startup.
3. Read it with `GLOBAL_GET` (or `GLOBAL_GET_CACHED` in hot code).
4. Document it in `doc/classes/ProjectSettings.xml`.
5. Check it in the editor and run `--doctool`.

## How it works
- One line defines a setting: **name**, **type and hint** (which field), **default**.
- Only values that **differ from the default** go to `project.godot`. The default is what every existing project gets.

<!-- embed: scene/main/load_request.cpp#L163 -->
```cpp
GLOBAL_DEF(PropertyInfo(Variant::INT, "application/run/load_request_frame_budget_msec", PROPERTY_HINT_RANGE, "0,100,1,or_greater,suffix:ms"), 8);
```
<sub>[`scene/main/load_request.cpp`, line 163](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/scene/main/load_request.cpp#L163)</sub>
<!-- /embed -->

## Where the files go
A setting is defined by the part of the engine that uses it, in a function that runs once at startup.

| Where | Use when | Example |
|---|---|---|
| static `register_settings()`, called from `register_core_types()` / `register_scene_types()` | a class with several settings | [`resource_text_serializer.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/core/io/resource_text_serializer.cpp), called in [`core/register_core_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/core/register_core_types.cpp) |
| `initialize()` of your class | one setting, init exists | [`scene/main/load_request.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/main/load_request.cpp) |
| `define_project_settings()` in a module | optional module | [`modules/gltf/resource_format_gltf.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/modules/gltf/resource_format_gltf.cpp) |
| `ProjectSettings::_register()` | small change in an existing Godot area | [`core/config/project_settings.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/core/config/project_settings.cpp) |

- Prefer your **own** file over Godot's big `project_settings.cpp`. Merges stay easy.
- Docs for every setting: [`doc/classes/ProjectSettings.xml`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/doc/classes/ProjectSettings.xml).

<!-- embed: core/io/resource_text_serializer.cpp#L99-L107 -->
```cpp
void ResourceTextSerializer::register_settings() {
    GLOBAL_DEF(SETTING_INDENT, "  ");
    GLOBAL_DEF(SETTING_ENUMS_AS_NAMES, true);
    GLOBAL_DEF(SETTING_SORT_KEYS, false);
    GLOBAL_DEF(SETTING_FULL_PRECISION_FLOATS, false);
    GLOBAL_DEF(SETTING_CSV_DELIMITER, ",");
    GLOBAL_DEF(SETTING_CSV_HEADERS, true);
    GLOBAL_DEF(PropertyInfo(Variant::INT, SETTING_INI_VALUE_STYLE, PROPERTY_HINT_ENUM, "Plain,Godot Variant"), int(SerializerOptions::INI_VALUE_SYNTAX_GODOT_VARIANT));
    GLOBAL_DEF(SETTING_XML_DECLARATION, true);
```
<sub>[`core/io/resource_text_serializer.cpp`, lines 99–107](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/core/io/resource_text_serializer.cpp#L99-L107)</sub>
<!-- /embed -->

<!-- embed: core/register_core_types.cpp#L539 -->
```cpp
ResourceTextSerializer::register_settings();
```
<sub>[`core/register_core_types.cpp`, line 539](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/core/register_core_types.cpp#L539)</sub>
<!-- /embed -->

## Naming
- `area/group/name`, all `snake_case`.
- **area** = tab on the left (`application`, `audio`, `display`, `filesystem`, `rendering`, `debug`…). Reuse one if it fits.
- **group** = heading in that tab (`run`, `info`, `resources/text_formats`).
- **name** says what is *on*: `read_file_tags`, not `dont_read_file_tags`.
- Unit in the hint (`suffix:ms`); in the name only if unclear (`..._msec`).
- Used twice? Make a constant once:

<!-- embed: core/io/resource_text_serializer.cpp#L63-L69 -->
```cpp
static constexpr const char *SETTING_INDENT = "filesystem/resources/text_formats/indent";
static constexpr const char *SETTING_ENUMS_AS_NAMES = "filesystem/resources/text_formats/enums_as_names";
static constexpr const char *SETTING_SORT_KEYS = "filesystem/resources/text_formats/sort_keys";
static constexpr const char *SETTING_FULL_PRECISION_FLOATS = "filesystem/resources/text_formats/full_precision_floats";
static constexpr const char *SETTING_CSV_DELIMITER = "filesystem/resources/text_formats/csv_delimiter";
static constexpr const char *SETTING_CSV_HEADERS = "filesystem/resources/text_formats/csv_headers";
static constexpr const char *SETTING_INI_VALUE_STYLE = "filesystem/resources/text_formats/ini_value_style";
```
<sub>[`core/io/resource_text_serializer.cpp`, lines 63–69](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/core/io/resource_text_serializer.cpp#L63-L69)</sub>
<!-- /embed -->

- A typo in a name is no error: `GLOBAL_GET` just returns nothing.

## Step 1: Define it
- Without a `PropertyInfo` the type comes from the default value. For a hint (range, enum, file) pass a `PropertyInfo`.
- Make sure the function runs once at startup, **before** anything reads the setting.

<!-- embed: core/config/project_settings.cpp#L1824 -->
```cpp
GLOBAL_DEF("audio/general/read_file_tags", true);
```
<sub>[`core/config/project_settings.cpp`, line 1824](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/core/config/project_settings.cpp#L1824)</sub>
<!-- /embed -->

## Step 2: Read it
| Macro | Use when |
|---|---|
| `GLOBAL_GET("name")` | now and then (startup, file load) |
| `GLOBAL_GET_CACHED(type, "name")` | often (per frame, per file). Cached, updated on change. |

- Both return the value **with overrides** (feature tags like `.web`, `override.cfg`). That is what you want.
- Users can type anything into `project.godot`: clamp numbers, fall back for unknown enum values.

<!-- embed: scene/main/load_request.cpp#L847 -->
```cpp
const uint64_t budget_usec = uint64_t(MAX(int(GLOBAL_GET("application/run/load_request_frame_budget_msec")), 0)) * 1000;
```
<sub>[`scene/main/load_request.cpp`, line 847](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/scene/main/load_request.cpp#L847)</sub>
<!-- /embed -->

<!-- embed: scene/resources/audio/audio_stream_tags.cpp#L766 -->
```cpp
if (p_stream && GLOBAL_GET_CACHED(bool, "audio/general/read_file_tags")) {
```
<sub>[`scene/resources/audio/audio_stream_tags.cpp`, line 766](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/scene/resources/audio/audio_stream_tags.cpp#L766)</sub>
<!-- /embed -->

## Step 3: Document it
- No entry in `ProjectSettings.xml` = empty tooltip and failing CI.
- Build, run `--doctool` (adds the empty entry in order), write the text. Say what it does, what values mean, when to change it. Write `>` as `&gt;`.

```bash
<editor> --headless --doctool .
```
(`<editor>` = `bin/godot.windows.editor.x86_64.mono.exe`, `bin/godot.linuxbsd.editor.x86_64.mono` or `bin/godot.macos.editor.arm64.mono`; same on all systems)

<!-- embed: doc/classes/ProjectSettings.xml#L516-L518 -->
```xml
<member name="audio/general/read_file_tags" type="bool" setter="" getter="" default="true">
    If [code]true[/code], track information (title, artist, album, cover and so on, see [member AudioStream.title]) is read from the file when an [AudioStreamMP3], [AudioStreamWAV], [AudioStreamOggVorbis] or [AudioStreamOpus] is loaded from a buffer or file at runtime, and when such a file is imported. If [code]false[/code], the track information stays empty and the tags are not parsed. Can be overridden per file with the [code]info/read_file_tags[/code] import option.
</member>
```
<sub>[`doc/classes/ProjectSettings.xml`, lines 516–518](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/doc/classes/ProjectSettings.xml#L516-L518)</sub>
<!-- /embed -->

## Examples for every type
- **bool** (checkbox): see `read_file_tags` above.
- **int with a range** (spin box). Hint `"min,max,step"` + `or_greater` / `or_less` / `suffix:ms`: see `load_request_frame_budget_msec` above.
- **float with a range.** Write the default as `30.0`, not `30`.

<!-- embed: modules/gltf/resource_format_gltf.cpp#L48 -->
```cpp
GLOBAL_DEF(PropertyInfo(Variant::FLOAT, "filesystem/scene_formats/animation_fps", PROPERTY_HINT_RANGE, "1,120,1"), 30.0);
```
<sub>[`modules/gltf/resource_format_gltf.cpp`, line 48](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/modules/gltf/resource_format_gltf.cpp#L48)</sub>
<!-- /embed -->

- **String:** plain text field.

<!-- embed: core/io/resource_text_serializer.cpp#L100 -->
```cpp
GLOBAL_DEF(SETTING_INDENT, "  ");
```
<sub>[`core/io/resource_text_serializer.cpp`, line 100](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/core/io/resource_text_serializer.cpp#L100)</sub>
<!-- /embed -->

- **File, save file, folder:** `PROPERTY_HINT_FILE` + filter, `PROPERTY_HINT_SAVE_FILE`, `PROPERTY_HINT_DIR`.

<!-- embed: core/config/project_settings.cpp#L1814 -->
```cpp
GLOBAL_DEF_BASIC(PropertyInfo(Variant::STRING, "audio/buses/default_bus_layout", PROPERTY_HINT_FILE, "*.tres"), "res://default_bus_layout.tres");
```
<sub>[`core/config/project_settings.cpp`, line 1814](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/core/config/project_settings.cpp#L1814)</sub>
<!-- /embed -->

<!-- embed: main/performance_recorder.cpp#L959 -->
```cpp
GLOBAL_DEF(PropertyInfo(Variant::STRING, "debug/performance_recording/output_path", PROPERTY_HINT_SAVE_FILE, "*.csv"), "");
```
<sub>[`main/performance_recorder.cpp`, line 959](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/main/performance_recorder.cpp#L959)</sub>
<!-- /embed -->

<!-- embed: scene/main/screenshot_server.cpp#L171 -->
```cpp
GLOBAL_DEF(PropertyInfo(Variant::STRING, SETTING_FOLDER, PROPERTY_HINT_DIR), "user://screenshots");
```
<sub>[`scene/main/screenshot_server.cpp`, line 171](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/scene/main/screenshot_server.cpp#L171)</sub>
<!-- /embed -->

- **Enum (drop-down):** a fixed choice is an `int` setting; the hint lists names **in enum order**. Never a string the user must type.

<!-- embed: core/io/resource_text_serializer.cpp#L106 -->
```cpp
GLOBAL_DEF(PropertyInfo(Variant::INT, SETTING_INI_VALUE_STYLE, PROPERTY_HINT_ENUM, "Plain,Godot Variant"), int(SerializerOptions::INI_VALUE_SYNTAX_GODOT_VARIANT));
```
<sub>[`core/io/resource_text_serializer.cpp`, line 106](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/core/io/resource_text_serializer.cpp#L106)</sub>
<!-- /embed -->

<!-- embed: core/io/serializer_options.h#L43-L47 -->
```cpp
enum IniValueSyntax {
    INI_VALUE_SYNTAX_PLAIN, // Plain text that other tools can read (`name=Ann`, `size=1, 2`).
    INI_VALUE_SYNTAX_GODOT_VARIANT, // Godot Variant syntax like ConfigFile (`name="Ann"`, `size=Vector2(1, 2)`).
    INI_VALUE_SYNTAX_MAX,
};
```
<sub>[`core/io/serializer_options.h`, lines 43–47](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/core/io/serializer_options.h#L43-L47)</sub>
<!-- /embed -->

- Read as `int`, cast to the enum, fall back for unknown values:

<!-- embed: core/io/resource_text_serializer.cpp#L134 -->
```cpp
const int ini_style = settings->has_setting(SETTING_INI_VALUE_STYLE) ? int(settings->get_setting_with_override(SETTING_INI_VALUE_STYLE)) : int(SerializerOptions::INI_VALUE_SYNTAX_GODOT_VARIANT);
```
<sub>[`core/io/resource_text_serializer.cpp`, line 134](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/core/io/resource_text_serializer.cpp#L134)</sub>
<!-- /embed -->

- **Never renumber or reorder** released values. Projects store the number. Add at the end.
- Gaps in numbers: write them into the hint: `"Low:0,Medium:1,High:4"`.
- Use your class enum (bound with `BIND_ENUM_CONSTANT`), so setting, API and C# agree.
- Changing lists have special hints: `PROPERTY_HINT_AUDIO_BUS`, `PROPERTY_HINT_LOCALE_ID`, `PROPERTY_HINT_INPUT_NAME`; free text with suggestions: `PROPERTY_HINT_ENUM_SUGGESTION`.

## Basic or advanced, restart, per platform
| Macro | Shown | Restart needed |
|---|---|---|
| `GLOBAL_DEF` | only with **Advanced Settings** | no |
| `GLOBAL_DEF_BASIC` | always | no |
| `GLOBAL_DEF_RST` | only with Advanced Settings | yes |
| `GLOBAL_DEF_RST_BASIC` | always | yes |

- **Basic** only for settings most projects touch. In doubt: advanced.
- **RST** when the value is read once at startup.
- **Per platform:** users add overrides like `name.web`; `GLOBAL_GET` picks the right one. If *your default* differs per platform, define both:

<!-- embed: core/config/project_settings.cpp#L1816-L1817 -->
```cpp
GLOBAL_DEF(PropertyInfo(Variant::INT, "audio/general/default_playback_type", PROPERTY_HINT_ENUM, "Stream,Sample"), 0);
GLOBAL_DEF(PropertyInfo(Variant::INT, "audio/general/default_playback_type.web", PROPERTY_HINT_ENUM, "Stream,Sample"), 1);
```
<sub>[`core/config/project_settings.cpp`, lines 1816–1817](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/core/config/project_settings.cpp#L1816-L1817)</sub>
<!-- /embed -->

- Think of the **Web export**: is the default right for single-threaded, low memory?

## Watch out
- *Setting not shown* → it is advanced (turn on **Advanced Settings**), or the function with `GLOBAL_DEF` never runs.
- *Always the default* → typo in the name when reading. Use a constant.
- *CI "Check for class reference updates"* → no `ProjectSettings.xml` entry, or `--doctool` diff not committed.

## From GDScript, C# or GDExtension?
Yes, through the `ProjectSettings` singleton, in an editor plugin (`_enable_plugin()` / `_enter_tree()`). Four calls replace `GLOBAL_DEF`:

- `set_setting()` (only if it does not exist), `set_initial_value()`, `add_property_info()`, `set_as_basic()`.
- C#: `SetSetting`, `SetInitialValue`, `AddPropertyInfo`, `SetAsBasic`; read with `GetSettingWithOverride`.
- C++ (GDExtension): same calls on `ProjectSettings::get_singleton()` from `godot_cpp`. The `GLOBAL_DEF` macros are engine-only.
- A script setting appears only after the plugin ran once and has no tooltip. Settings all our games need go into the engine.

```gdscript
@tool
extends EditorPlugin

const QUALITY := "my_game/graphics/quality"

func _enable_plugin() -> void:
	if not ProjectSettings.has_setting(QUALITY):
		ProjectSettings.set_setting(QUALITY, 1)
	ProjectSettings.set_initial_value(QUALITY, 1)
	ProjectSettings.add_property_info({"name": QUALITY, "type": TYPE_INT, "hint": PROPERTY_HINT_ENUM, "hint_string": "Low,Medium,High"})
```

## Checklist
- [ ] Name `area/group/name` in `snake_case`; constant if used twice.
- [ ] Right type and hint: range, enum, file/dir.
- [ ] Sensible default (also for the Web).
- [ ] Defined in your own file, in a function that runs at startup.
- [ ] Read with `GLOBAL_GET` / `GLOBAL_GET_CACHED`; values clamped, unknown enum values fall back.
- [ ] `GLOBAL_DEF_RST` if read only at startup; `_BASIC` only for common settings.
- [ ] `ProjectSettings.xml` entry; `--doctool` without diff.
- [ ] Enum values never renumbered.
- [ ] Editor check: right tab and group, field looks right, tooltip shows, a changed value lands in `project.godot`.

See also: [How to choose a class kind](How-To-Nodes-And-Resources), [How to add an Editor Setting](How-To-Add-Editor-Settings), [Settings Servers](Settings-Servers).
