# How to add a Project Setting

**Project Settings** (Project > Project Settings) are the switches a game developer sets once per project; they are saved in `project.godot`. This page shows how to add a new one in the engine: a plain `bool`, `int`, `float` or `String`, and a drop-down (**enum**, shown as an `OptionButton`). All examples are real settings of this fork.

Not to confuse with:
- **Editor Settings** (Editor > Editor Settings): personal preferences of the person using the editor, saved outside the project. They use `EDITOR_DEF` / `EDITOR_GET` instead, but work the same way.
- **Player settings** (volume, resolution, language a player chooses in the game): these are our [Settings Servers](Settings-Servers), not Project Settings.

Code links point to a fixed commit, so the line numbers stay correct even when the files change later.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Where the code goes](#where-the-code-goes)<br>
3\. [How to name a setting](#how-to-name-a-setting)<br>
4\. [Step by step](#step-by-step)<br>
&emsp;4.1\. [Define it](#define-it)<br>
&emsp;4.2\. [Read it](#read-it)<br>
&emsp;4.3\. [Document it](#document-it)<br>
5\. [Examples for every type](#examples-for-every-type)<br>
&emsp;5.1\. [bool](#bool)<br>
&emsp;5.2\. [int with a range](#int-with-a-range)<br>
&emsp;5.3\. [float with a range](#float-with-a-range)<br>
&emsp;5.4\. [String, file and folder](#string-file-and-folder)<br>
&emsp;5.5\. [Enum (drop-down / OptionButton)](#enum-drop-down--optionbutton)<br>
6\. [Basic or advanced, restart, per platform](#basic-or-advanced-restart-per-platform)<br>
7\. [Can I do this from GDScript, C# or GDExtension?](#can-i-do-this-from-gdscript-c-or-gdextension)<br>
8\. [Checklist and common mistakes](#checklist-and-common-mistakes)
<!-- /toc -->

## How it works

One line defines a setting: its **name**, its **type and hint** (which field the Project Settings window shows), and its **default value**:

```cpp
GLOBAL_DEF(PropertyInfo(Variant::INT, "application/run/load_request_frame_budget_msec", PROPERTY_HINT_RANGE, "0,100,1,or_greater,suffix:ms"), 8);
```

From then on the setting appears in the Project Settings window, and your code reads it with `GLOBAL_GET("...")`. Only values that **differ from the default** are written to `project.godot`. So the default you give is also what every existing project gets.

## Where the code goes

There is no single "settings file". A setting is defined **by the part of the engine that uses it**, in a function that runs once at startup:

| Where | When to use | Example |
|---|---|---|
| a static `register_settings()` of your class, called from `register_core_types()` / `register_scene_types()` | a server or class of yours that has several settings | [`ResourceTextSerializer::register_settings()`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/core/io/resource_text_serializer.cpp#L99-L108), called in [`core/register_core_types.cpp` line 539](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/core/register_core_types.cpp#L539) |
| the `initialize()` of your class | a class with one setting that already has an init function | [`LoadRequest::initialize()`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/main/load_request.cpp#L161-L165) |
| a `define_project_settings()` in a module | settings of an optional module | [`modules/gltf/resource_format_gltf.cpp` (lines 45–51)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/modules/gltf/resource_format_gltf.cpp#L45-L51) |
| `ProjectSettings::_register()` | only for small changes in an existing Godot area | [`core/config/project_settings.cpp` line 1824](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/core/config/project_settings.cpp#L1824) |

Prefer your **own** file over adding lines to Godot's big `project_settings.cpp`: it keeps merges with Godot easy.

**Documentation** of every setting goes into one file: `doc/classes/ProjectSettings.xml`.

## How to name a setting

The name is a path with three parts: `area/group/name`, all `snake_case`.

- **area** = the tab on the left of the Project Settings window: `application`, `audio`, `display`, `filesystem`, `rendering`, `debug`, `input_devices`, … Use an existing one if it fits.
- **group** = the heading inside that tab: `run`, `info`, `resources/text_formats`, …
- **name** = what it controls. Booleans say what is *on*: `read_file_tags`, not `dont_read_file_tags`.
- Put the unit in the hint (`suffix:ms`), and in the name only if it would be unclear otherwise (`..._msec`).

Examples: `audio/info/read_file_tags`, `application/run/load_request_frame_budget_msec`, `filesystem/resources/text_formats/ini_value_style`.

If you use the name in more than one place, put it in a constant once, like [`resource_text_serializer.cpp` (lines 63–69)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/core/io/resource_text_serializer.cpp#L63-L69):

```cpp
static constexpr const char *SETTING_INDENT = "filesystem/resources/text_formats/indent";
static constexpr const char *SETTING_INI_VALUE_STYLE = "filesystem/resources/text_formats/ini_value_style";
```

A typo in a setting name is not an error: `GLOBAL_GET` simply returns nothing.

## Step by step

### Define it

```cpp
#include "core/config/project_settings.h"

void MyServer::register_settings() {
	GLOBAL_DEF("audio/info/read_file_tags", true);
}
```

Without a `PropertyInfo`, the type comes from the default value (`true` → bool, `"  "` → String). As soon as you want a hint (range, enum, file), pass a `PropertyInfo` like in the next section.

Make sure the function is called once at startup (from `register_core_types()`, `register_scene_types()`, the module's `initialize_..._module()`, …), **before** anything reads the setting.

### Read it

| Macro | Use it when |
|---|---|
| `GLOBAL_GET("name")` | you read it now and then (at startup, when a file is loaded) |
| `GLOBAL_GET_CACHED(type, "name")` | you read it often, e.g. every frame or for every file. It caches the value and updates it when the setting changes. |

```cpp
// LoadRequest, every frame while loading: scene/main/load_request.cpp line 847
const uint64_t budget_usec = uint64_t(MAX(int(GLOBAL_GET("application/run/load_request_frame_budget_msec")), 0)) * 1000;

// Every loaded audio file: scene/resources/audio/audio_stream_tags.cpp line 766
if (p_stream && GLOBAL_GET_CACHED(bool, "audio/info/read_file_tags")) {
```

Both return the value **with overrides** (feature tags like `.web`, `override.cfg`), which is what you want almost always.

Treat the value with care: users can type anything into `project.godot`. Clamp numbers (`MAX(..., 0)` above) and fall back to the default for unknown enum values.

### Document it

Every setting needs an entry in [`doc/classes/ProjectSettings.xml`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/doc/classes/ProjectSettings.xml#L516-L518), otherwise the tooltip is empty and the CI fails. Easiest way: build, then run `--doctool` (it adds the empty entry in alphabetical order), and write the text:

```bash
bin/godot.windows.editor.x86_64.mono.exe --headless --doctool .
```

```xml
<member name="audio/info/read_file_tags" type="bool" setter="" getter="" default="true">
	If [code]true[/code], track information (title, artist, album, cover and so on, see [member AudioStream.title]) is read from the file when ...
</member>
```

Say what it does, what the values mean, and when to change it. Write `>` as `&gt;`. Run `--doctool` again: `git status` must not show new changes.

## Examples for every type

### bool

A checkbox. [`core/config/project_settings.cpp` line 1824](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/core/config/project_settings.cpp#L1824):

```cpp
GLOBAL_DEF("audio/info/read_file_tags", true);
```

### int with a range

A spin box with limits. Hint string: `"min,max,step"`, then optional extras: `or_greater` / `or_less` (allow values outside by typing), `suffix:ms` (unit shown after the number). [`scene/main/load_request.cpp` line 163](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/main/load_request.cpp#L163):

```cpp
GLOBAL_DEF(PropertyInfo(Variant::INT, "application/run/load_request_frame_budget_msec", PROPERTY_HINT_RANGE, "0,100,1,or_greater,suffix:ms"), 8);
```

### float with a range

Same as int, with a `float` type and default. Use a step like `0.01` for fine values. [`modules/gltf/resource_format_gltf.cpp` line 48](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/modules/gltf/resource_format_gltf.cpp#L48):

```cpp
GLOBAL_DEF(PropertyInfo(Variant::FLOAT, "filesystem/scene_formats/animation_fps", PROPERTY_HINT_RANGE, "1,120,1"), 30.0);
```

Write the default as a float (`30.0`, not `30`), so the stored value is a float too.

### String, file and folder

A plain text field ([`resource_text_serializer.cpp` line 100](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/core/io/resource_text_serializer.cpp#L100)):

```cpp
GLOBAL_DEF(SETTING_INDENT, "  ");
```

With a file dialog (`PROPERTY_HINT_FILE` + filter), a save dialog (`PROPERTY_HINT_SAVE_FILE`) or a folder dialog (`PROPERTY_HINT_DIR`):

```cpp
GLOBAL_DEF(PropertyInfo(Variant::STRING, "audio/mixer/default_layout", PROPERTY_HINT_FILE, "*.tres,*.res"), "");
GLOBAL_DEF(PropertyInfo(Variant::STRING, "debug/performance_recording/output_path", PROPERTY_HINT_SAVE_FILE, "*.csv"), "");
GLOBAL_DEF(PropertyInfo(Variant::STRING, SETTING_FOLDER, PROPERTY_HINT_DIR), "user://screenshots");
```

A list of files: `PACKED_STRING_ARRAY` with a typed hint, as in `filesystem/resources/preloads`:

```cpp
GLOBAL_DEF(PropertyInfo(Variant::PACKED_STRING_ARRAY, "filesystem/resources/preloads", PROPERTY_HINT_TYPE_STRING, vformat("%d/%d:*.tres,*.res", Variant::STRING, PROPERTY_HINT_FILE)), PackedStringArray());
```

### Enum (drop-down / OptionButton)

A fixed choice is an **enum**, never a string the user has to type correctly. The setting stores an `int`; the hint string lists the names that the drop-down shows, **in the order of the enum values**. [`resource_text_serializer.cpp` line 106](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/core/io/resource_text_serializer.cpp#L106):

```cpp
GLOBAL_DEF(PropertyInfo(Variant::INT, SETTING_INI_VALUE_STYLE, PROPERTY_HINT_ENUM, "Plain,Godot Variant"), int(SerializerOptions::INI_VALUE_STYLE_GODOT_VARIANT));
```

The matching enum, [`core/io/serializer_options.h` (line 43)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/core/io/serializer_options.h#L43):

```cpp
enum IniValueStyle {
	INI_VALUE_STYLE_PLAIN,         // 0 = "Plain"
	INI_VALUE_STYLE_GODOT_VARIANT, // 1 = "Godot Variant"
	INI_VALUE_STYLE_MAX,           // Not in the drop-down.
};
```

Read it as an `int` and turn it into the enum, with a fallback for unknown values ([line 134](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/core/io/resource_text_serializer.cpp#L134)):

```cpp
const int ini_style = settings->has_setting(SETTING_INI_VALUE_STYLE) ? int(settings->get_setting_with_override(SETTING_INI_VALUE_STYLE)) : int(SerializerOptions::INI_VALUE_STYLE_GODOT_VARIANT);
```

Things to watch with enums:

- **Never renumber or reorder** the values once released: projects store the number, not the name. Add new values at the end.
- If the numbers have gaps, write them into the hint: `"Low:0,Medium:1,High:4"`.
- Use the enum of your class (bound with `BIND_ENUM_CONSTANT`), so the same values work in the setting, in the API and in C#.
- For a list of names that changes (audio buses, locales, input actions) there are special hints instead of an enum: `PROPERTY_HINT_AUDIO_BUS`, `PROPERTY_HINT_LOCALE_ID`, `PROPERTY_HINT_INPUT_NAME`. For free text with suggestions: `PROPERTY_HINT_ENUM_SUGGESTION`.

## Basic or advanced, restart, per platform

There are four variants of the macro:

| Macro | Shown | Needs a restart of the editor |
|---|---|---|
| `GLOBAL_DEF` | only with **Advanced Settings** on | no |
| `GLOBAL_DEF_BASIC` | always | no |
| `GLOBAL_DEF_RST` | only with Advanced Settings on | yes |
| `GLOBAL_DEF_RST_BASIC` | always | yes |

- **Basic** only for settings most projects will touch. When in doubt: advanced.
- **RST** when your code reads the value only once at startup (for example in `initialize()`): the editor then tells the user to restart.

**Per platform:** a user can add an override with a feature tag, like `audio/general/default_playback_type.web`. You don't have to do anything for that, `GLOBAL_GET` picks the right value. If *your default* must differ per platform, define both, as Godot does in [`project_settings.cpp` (lines 1816–1817)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/core/config/project_settings.cpp#L1816-L1817):

```cpp
GLOBAL_DEF(PropertyInfo(Variant::INT, "audio/general/default_playback_type", PROPERTY_HINT_ENUM, "Stream,Sample"), 0);
GLOBAL_DEF(PropertyInfo(Variant::INT, "audio/general/default_playback_type.web", PROPERTY_HINT_ENUM, "Stream,Sample"), 1);
```

Think of the **Web export** for every setting: is the default right on a single-threaded, low-memory platform?

## Can I do this from GDScript, C# or GDExtension?

Yes, through the `ProjectSettings` singleton. Do it in an editor plugin (`_enable_plugin()` or `_enter_tree()`), because a setting must exist **in the editor** to be shown and saved. Four calls replace `GLOBAL_DEF`: set the value (only if it doesn't exist yet), set the default, describe the field, and optionally make it basic.

**GDScript**
```gdscript
@tool
extends EditorPlugin

const QUALITY := "my_game/graphics/quality"

func _enable_plugin() -> void:
	if not ProjectSettings.has_setting(QUALITY):
		ProjectSettings.set_setting(QUALITY, 1)
	ProjectSettings.set_initial_value(QUALITY, 1)
	ProjectSettings.add_property_info({
		"name": QUALITY,
		"type": TYPE_INT,
		"hint": PROPERTY_HINT_ENUM,
		"hint_string": "Low,Medium,High",
	})
	ProjectSettings.set_as_basic(QUALITY, true)

# Anywhere in the game:
# var quality: int = ProjectSettings.get_setting_with_override(QUALITY)
```

**C#**
```csharp
#if TOOLS
using Godot;

[Tool]
public partial class MySettingsPlugin : EditorPlugin
{
    private const string Quality = "my_game/graphics/quality";

    public override void _EnablePlugin()
    {
        if (!ProjectSettings.HasSetting(Quality))
        {
            ProjectSettings.SetSetting(Quality, 1);
        }
        ProjectSettings.SetInitialValue(Quality, 1);
        ProjectSettings.AddPropertyInfo(new Godot.Collections.Dictionary
        {
            { "name", Quality },
            { "type", (int)Variant.Type.Int },
            { "hint", (int)PropertyHint.Enum },
            { "hint_string", "Low,Medium,High" },
        });
        ProjectSettings.SetAsBasic(Quality, true);
    }
}
#endif

// Anywhere in the game:
// int quality = ProjectSettings.GetSettingWithOverride(Quality).AsInt32();
```

**C++ (GDExtension)**: the same four calls on `ProjectSettings::get_singleton()` from `godot_cpp`. The `GLOBAL_DEF` macros are engine-only.

Differences to engine settings: a script setting appears only after the plugin ran once, and it has no tooltip from `ProjectSettings.xml`. For settings that all our games need, put them into the engine.

## Checklist and common mistakes

- [ ] Name `area/group/name` in `snake_case`, in an existing area if one fits; constant if used more than once.
- [ ] Right type and hint: range for numbers, enum for a fixed choice, file/dir for paths.
- [ ] Sensible default (also for the Web); the default is what all existing projects get.
- [ ] Defined in your own file, in a function that runs at startup.
- [ ] Read with `GLOBAL_GET` (or `GLOBAL_GET_CACHED` in hot code); values clamped, unknown enum values fall back.
- [ ] `GLOBAL_DEF_RST` if it's only read at startup; `_BASIC` only for common settings.
- [ ] Entry in `doc/classes/ProjectSettings.xml`; `--doctool` without a diff.
- [ ] Enum values never renumbered.
- [ ] Editor check: the setting is in the right tab/group, the field looks right, the tooltip shows your text, a changed value lands in `project.godot`.

Typical errors:

- *The setting doesn't show up* → it's advanced (turn on **Advanced Settings**), or the function with `GLOBAL_DEF` never runs.
- *The value is always the default* → typo in the name when reading. Use a constant.
- *CI fails at "Check for class reference updates"* → no entry in `ProjectSettings.xml` or `--doctool` diff not committed.

See also: [How to add a new Node or Resource](How-To-Nodes-And-Resources), [Settings Servers](Settings-Servers) (player settings).
