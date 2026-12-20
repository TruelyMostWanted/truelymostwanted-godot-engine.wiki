# EditorSettings

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Godot's settings of the editor on this computer. This page lists only what this engine adds.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Decisions](#decisions)<br>
4\. [Settings](#settings)<br>
5\. [Setting Descriptions](#setting-descriptions)<br>
&emsp;5.1\. [data_files/json/max_file_size_mb](#data_filesjsonmax_file_size_mb)<br>
&emsp;5.2\. [data_files/csv/max_file_size_mb](#data_filescsvmax_file_size_mb)<br>
&emsp;5.3\. [data_files/ini/max_file_size_mb](#data_filesinimax_file_size_mb)<br>
&emsp;5.4\. [data_files/xml/max_file_size_mb](#data_filesxmlmax_file_size_mb)<br>
&emsp;5.5\. [data_files/yaml/max_file_size_mb](#data_filesyamlmax_file_size_mb)<br>
&emsp;5.6\. [data_files/toml/max_file_size_mb](#data_filestomlmax_file_size_mb)<br>
&emsp;5.7\. [data_files/binary/max_file_size_mb](#data_filesbinarymax_file_size_mb)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds one size limit per data format for the editor.
- **Does not:** limit a game. Loading and saving in a game has no size limit.
- **Used by:** the Tables dock, the Tree dock, the Script tab and the preview in the inspector.
- **Data model:** [#864](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/864)

## Description

Above its limit a data file is not loaded as a whole by a click. You find the limits under Editor Settings, Data Files. They belong to your computer, not to the project, because a fast computer can take more.

`data_files/docks/max_file_size_mb` and `filesystem/data_tables/document_limit_mb` in the project settings are gone. A project that still has them opens without an error, the old values are ignored.

## Decisions

- **Why 4 MiB?** It is the limit the docks have today. Decided in [#866](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/866).
- **Why one number per format?** They cost differently: a large CSV file is easy, a JSON file of the same size is not. Decided in [#873](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/873).
- **What about `text_editor/data_files/live_parse_max_size_mb`?** It stays. It only decides up to which size the text is checked while you type. (decided by the agent, 2026-12-19)
- **Are the old values taken over?** No. They belonged to the project, the new ones belong to the computer. (decided by the agent, 2026-12-19)

## Settings

| Type | Name | Default |
|---|---|---|
| `int` | [data_files/json/max_file_size_mb](#data_filesjsonmax_file_size_mb) | `4` |
| `int` | [data_files/csv/max_file_size_mb](#data_filescsvmax_file_size_mb) | `4` |
| `int` | [data_files/ini/max_file_size_mb](#data_filesinimax_file_size_mb) | `4` |
| `int` | [data_files/xml/max_file_size_mb](#data_filesxmlmax_file_size_mb) | `4` |
| `int` | [data_files/yaml/max_file_size_mb](#data_filesyamlmax_file_size_mb) | `4` |
| `int` | [data_files/toml/max_file_size_mb](#data_filestomlmax_file_size_mb) | `4` |
| `int` | [data_files/binary/max_file_size_mb](#data_filesbinarymax_file_size_mb) | `4` |

## Setting Descriptions

### data_files/json/max_file_size_mb
`int` **data_files/json/max_file_size_mb** = `4`

Size in MiB up to which a JSON file is loaded as a whole. Above it, the Tables dock shows it page by page and the Script tab shows a notice. On invalid input: a value below 1 counts as 1.

### data_files/csv/max_file_size_mb
`int` **data_files/csv/max_file_size_mb** = `4`

Size in MiB up to which a CSV file is loaded as a whole. Above it, the Tables dock shows it page by page and the Script tab shows a notice. On invalid input: a value below 1 counts as 1.

### data_files/ini/max_file_size_mb
`int` **data_files/ini/max_file_size_mb** = `4`

Size in MiB up to which an INI file is loaded as a whole. Above it, it opens as text only, after the notice in the Script tab. On invalid input: a value below 1 counts as 1.

### data_files/xml/max_file_size_mb
`int` **data_files/xml/max_file_size_mb** = `4`

Size in MiB up to which an XML file is loaded as a whole. Above it, it opens as text only, after the notice in the Script tab. On invalid input: a value below 1 counts as 1.

### data_files/yaml/max_file_size_mb
`int` **data_files/yaml/max_file_size_mb** = `4`

Size in MiB up to which a YAML file is loaded as a whole. Above it, it opens as text only, after the notice in the Script tab. On invalid input: a value below 1 counts as 1.

### data_files/toml/max_file_size_mb
`int` **data_files/toml/max_file_size_mb** = `4`

Size in MiB up to which a TOML file is loaded as a whole. Above it, it opens as text only, after the notice in the Script tab. On invalid input: a value below 1 counts as 1.

### data_files/binary/max_file_size_mb
`int` **data_files/binary/max_file_size_mb** = `4`

Size in MiB up to which a binary file is loaded as a whole. Above it, the Tables dock shows only a notice, it has no text. On invalid input: a value below 1 counts as 1.

## Example

**GDScript**
```gdscript
@tool
extends EditorScript

func _run() -> void:
	var settings := EditorInterface.get_editor_settings()
	settings.set_setting("data_files/csv/max_file_size_mb", 32)
```

**C#**
```csharp
[Tool]
public partial class RaiseCsvLimit : EditorScript
{
    public override void _Run()
    {
        EditorSettings settings = EditorInterface.Singleton.GetEditorSettings();
        settings.SetSetting(name: "data_files/csv/max_file_size_mb", value: 32);
    }
}
```

## Guides

- No guide yet.
