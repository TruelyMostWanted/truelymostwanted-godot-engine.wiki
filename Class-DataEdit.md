# DataEdit

**Inherits:** [CodeEdit](https://docs.godotengine.org/en/stable/classes/class_codeedit.html)

A code editor that highlights and checks JSON, CSV, INI, XML, YAML and TOML text while you type.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [checked(state: int)](#checkedstate-int)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum CheckState](#enum-checkstate)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [check_delay](#check_delay)<br>
&emsp;6.2\. [format](#format)<br>
&emsp;6.3\. [max_check_size](#max_check_size)<br>
&emsp;6.4\. [schema](#schema)<br>
&emsp;6.5\. [target](#target)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [check](#check)<br>
&emsp;7.2\. [get_check_state](#get_check_state)<br>
&emsp;7.3\. [get_error_column](#get_error_column)<br>
&emsp;7.4\. [get_error_line](#get_error_line)<br>
&emsp;7.5\. [get_error_message](#get_error_message)<br>
&emsp;7.6\. [get_issue_lines](#get_issue_lines)<br>
&emsp;7.7\. [get_validation](#get_validation)<br>
&emsp;7.8\. [splice](#splice)<br>
8\. [Theme Properties](#theme-properties)<br>
9\. [Measurements](#measurements)
<!-- /toc -->

## Description

`DataEdit` is a [CodeEdit](https://docs.godotengine.org/en/stable/classes/class_codeedit.html) for the text formats of [DataTable](https://docs.godotengine.org/en/stable/classes/class_datatable.html). It colors the text by `format` and, when the user stops typing for `check_delay` seconds, parses the text and shows the result: the line of a parse error, or the lines of the issues of a `schema`, is marked with a background color and an `!` in a gutter, and the gutter's tooltip shows the message. The state of the last check is in `get_check_state()` and the signal `checked` reports a change of it, so a parent can show a status line or disable a save button.

**Target:** with a `target` (a [JSON](https://docs.godotengine.org/en/stable/classes/class_json.html), CSV, INI, XML, YAML or TOML resource) the check parses the text into it with kept text, so the target is always the data of the text. Without a target, a temporary instance of the format is used and thrown away. A target that already holds the text of the edit (for example after a patch of a dock) is not parsed again, so it emits `Resource.changed` only when its text differs.

**Text only:** `DataEdit` never writes data: the text is the only source, so comments, key order and formatting are kept. Read the data from `target.data`.

**Size:** a check after a pause of typing runs up to 256 KiB. Above that, and up to `max_check_size`, only `check()` runs and the state is `CHECK_STATE_SKIPPED` until then. Nothing runs per frame: one internal [Timer](https://docs.godotengine.org/en/stable/classes/class_timer.html) restarts when the text changes.

**Platforms:** all platforms, in the editor and in exported games. The check parses on the main thread, so it is bounded by the delay and the size limits (also on the Web).

**GDScript**
```gdscript
var mod = YAML.new()
var edit = DataEdit.new()
edit.target = mod # format becomes DataTable.FORMAT_YAML
edit.schema = load("res://mods/mod_schema.tres")
edit.text = FileAccess.get_file_as_string("user://mods/castle/mod.yaml")
edit.checked.connect(func(state): save_button.disabled = state != DataEdit.CHECK_STATE_VALID)
add_child(edit)
```

**C#**
```csharp
var mod = new Yaml();
var edit = new DataEdit { Target = mod, Schema = GD.Load<DataTableSchema>("res://mods/mod_schema.tres") };
edit.Text = FileAccess.GetFileAsString("user://mods/castle/mod.yaml");
edit.Checked += state => saveButton.Disabled = state != DataEdit.CheckState.Valid;
AddChild(edit);
```

**C++ (GDExtension)**
```cpp
Ref<YAML> mod = memnew(YAML);
DataEdit *edit = memnew(DataEdit);
edit->set_target(mod); // format becomes DataTable.FORMAT_YAML
edit->set_schema(schema); // Ref<DataTableSchema> loaded from "res://mods/mod_schema.tres"
edit->set_text(FileAccess::get_file_as_string("user://mods/castle/mod.yaml"));
edit->connect("checked", callable_mp(this, &MyNode::_on_checked)); // Callable to save_button.set_disabled(state != DataEdit::CHECK_STATE_VALID)
add_child(edit);
```

## Properties

| Type | Name | Default |
|---|---|---|
| `float` | [check_delay](#check_delay) | `0.5` |
| `DataTable.Format` | [format](#format) | `0` |
| `int` | [max_check_size](#max_check_size) | `-1` |
| `DataTableSchema` | [schema](#schema) |  |
| `Resource` | [target](#target) |  |

## Methods

| Return | Signature |
|---|---|
| `void` | [check](#check)() |
| `DataEdit.CheckState` | [get_check_state](#get_check_state)() const |
| `int` | [get_error_column](#get_error_column)() const |
| `int` | [get_error_line](#get_error_line)() const |
| `String` | [get_error_message](#get_error_message)() const |
| `PackedInt32Array` | [get_issue_lines](#get_issue_lines)() const |
| `DataTableValidation` | [get_validation](#get_validation)() const |
| `void` | [splice](#splice)(from: `int`, to: `int`, text: `String`) |

## Signals

### checked(state: int)

Emitted after a check when the state, the error or the set of marked lines changed. Not emitted again when a check gives the same result.

## Enumerations

### enum CheckState

| Constant | Value | Description |
|---|---|---|
| `CHECK_STATE_UNCHECKED` | 0 | Not checked yet, the format was changed, or there is no checker for the format. |
| `CHECK_STATE_SKIPPED` | 1 | The text is above the limit of the check. Call `check()` to check it up to `max_check_size`. |
| `CHECK_STATE_VALID` | 2 | The text parses and, with a `schema`, has no issues. |
| `CHECK_STATE_INVALID` | 3 | The text has a parse error or schema issues. See `get_error_message()` and `get_issue_lines()`. |

## Property Descriptions

### check_delay
`float` **check_delay** = `0.5`

The time in seconds after the last change of the text before the text is checked. `0` turns the automatic check off; `check()` still works.

### format
`DataTable.Format` **format** = `0`
- `void set_format(value: DataTable.Format)`
- `DataTable.Format get_format()`

The format of the text. Only `DataTable.FORMAT_JSON`, `DataTable.FORMAT_CSV`, `DataTable.FORMAT_INI`, `DataTable.FORMAT_XML`, `DataTable.FORMAT_YAML` and `DataTable.FORMAT_TOML` are allowed; the other values print an error. Setting `target` sets the format. If the module of a format (YAML, TOML) is turned off, the text stays plain and one warning is printed.

### max_check_size
`int` **max_check_size** = `-1`
- `void set_max_check_size(value: int)`
- `int get_max_check_size()`

The largest text in bytes that `check()` parses. `-1` uses the project setting `ProjectSettings.application/data_tables/document_limit_mb`. Above the limit the state is `CHECK_STATE_SKIPPED`.

### schema
`DataTableSchema` **schema**
- `void set_schema(value: DataTableSchema)`
- `DataTableSchema get_schema()`

If set, the parsed data is validated against this schema and the lines of the issues are marked. The parse error comes first: without a parsed text there is nothing to validate.

### target
`Resource` **target**
- `void set_target(value: Resource)`
- `Resource get_target()`

The JSON, CSV, INI, XML, YAML or TOML resource that every check parses the text into (with kept text). Other resources print an error. Setting it sets `format`. Without a target, a temporary instance is used.

## Method Descriptions

### check
`void` **check**()

Checks the text now. Unlike the check after a pause of typing, it also runs above 256 KiB, up to `max_check_size`. Emits `checked` if the result changed. The check is synchronous: the state, error and issue lines are up to date when the method returns.

### get_check_state
`DataEdit.CheckState` **get_check_state**() const

Returns the state of the last check.

### get_error_column
`int` **get_error_column**() const

Returns the 1-based column of the parse error, or `0` if there is none or the column is unknown.

### get_error_line
`int` **get_error_line**() const

Returns the 1-based line of the parse error, or of the first schema issue with a line, or `0` if there is none or the line is unknown.

### get_error_message
`String` **get_error_message**() const

Returns the message of the parse error, or of the first schema issue (`"Line 5: ..."`), or an empty string while the state is not `CHECK_STATE_INVALID`.

### get_issue_lines
`PackedInt32Array` **get_issue_lines**() const

Returns the 1-based lines that are marked, sorted and without duplicates.

### get_validation
`DataTableValidation` **get_validation**() const

Returns the result of the validation against `schema` of the last check, or `null` if there was no schema or the text did not parse. At most 200 issues are collected per check.

### splice
`void` **splice**(from: `int`, to: `int`, text: `String`)

Replaces the characters from `from` up to, but not including, `to` by `text`, as one edit. The offsets count characters of `TextEdit.text`, where a line break is one character. The caret, the scroll position and the folded regions stay (the whole text is replaced by selecting all and inserting, never by `TextEdit.text`). The undo history of the edit is cleared afterwards, as after a reload of the file: whoever patches the text owns the undo of the patch.

## Theme Properties

| Type | Name | Default |
|---|---|---|
| `Color` | base_type_color | `Color(0.26, 1, 0.76, 1)` |
| `Color` | comment_color | `Color(0.8, 0.81, 0.82, 0.5)` |
| `Color` | function_color | `Color(0.34, 0.7, 1, 1)` |
| `Color` | keyword_color | `Color(1, 0.44, 0.52, 1)` |
| `Color` | mark_color | `Color(0.9, 0.29, 0.3, 0.2)` |
| `Color` | mark_gutter_color | `Color(0.9, 0.29, 0.3, 1)` |
| `Color` | member_variable_color | `Color(0.74, 0.88, 1, 1)` |
| `Color` | number_color | `Color(0.63, 1, 0.88, 1)` |
| `Color` | string_color | `Color(1, 0.93, 0.63, 1)` |
| `Color` | symbol_color | `Color(0.67, 0.79, 1, 1)` |

- **base_type_color**: the color of the sixth CSV column.
- **comment_color**: the color of comments.
- **function_color**: the color of XML tags, INI sections and TOML tables.
- **keyword_color**: the color of `true`, `false`, `null` and XML declarations.
- **mark_color**: the background color of a line with a parse error or a schema issue.
- **mark_gutter_color**: the color of the `!` in the gutter of a marked line.
- **member_variable_color**: the color of keys (YAML, TOML) and of XML attributes.
- **number_color**: the color of numbers.
- **string_color**: the color of strings.
- **symbol_color**: the color of brackets, separators and delimiters.

## Measurements

Windows 11, 24 threads, editor build with tests (`target=editor`, mono). Only JSON is measured; the other formats are parsed by their own parser and not measured.

| Case | Expected | Measured |
|---|---|---|
| JSON, 64 KiB check | under 100 ms | 3.8 ms |
| JSON, 256 KiB check | under 100 ms | 16.3 ms |
| JSON, 1 MiB check | under 500 ms | 82.7 ms |
