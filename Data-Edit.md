# Data Edit

`DataEdit` is a text editor for data files. It colors JSON, CSV, INI, XML, YAML and TOML and checks the text while you type: a parse error or a schema issue marks its line, and a signal tells your UI whether the text is valid. It never changes the text itself, so comments and formatting stay.

<!-- toc -->
**Contents**

1\. [A checked text editor](#a-checked-text-editor)<br>
2\. [How it works](#how-it-works)<br>
3\. [Check a text](#check-a-text)<br>
4\. [React to the result](#react-to-the-result)<br>
5\. [Parse into a resource](#parse-into-a-resource)<br>
6\. [Check against a schema](#check-against-a-schema)<br>
7\. [Patch the text](#patch-the-text)<br>
8\. [Large texts](#large-texts)<br>
9\. [Colors](#colors)<br>
10\. [Further](#further)<br>
&emsp;10.1\. [Reference](#reference)<br>
&emsp;10.2\. [Platforms](#platforms)<br>
11\. [Limitations](#limitations)<br>
12\. [Measurements](#measurements)
<!-- /toc -->

## A checked text editor

- The script editor opens data files in a `DataEdit`; games can use the same control for mod files, a settings editor or a console that accepts JSON.
- Before, the check lived inside the script editor and the colors came from the editor settings, so exported games had neither.
- `DataEdit` is a `CodeEdit`: gutters, folding, undo and the rest of the API work as usual.

![A JSON file in the script editor: the text is colored and the Data Tables dock below shows its rows](images/Data-Edit/json_valid.png)

Select the `DataEdit` in the Inspector to see its own properties, here for a YAML file:

![Inspector of a DataEdit: Format YAML, Target, Schema, Check Delay and Max Check Size, then the CodeEdit and TextEdit properties](images/Data-Edit/inspector_dataedit.png)

## How it works

- The format (`format`) picks the highlighter. After a pause of typing (`check_delay`, 0.5 s) one check parses the text.
- The result is a `CheckState`: `UNCHECKED`, `SKIPPED`, `VALID` or `INVALID`. The signal `checked(state)` is emitted when the state, the error or the set of marked lines changes.
- On `INVALID`, the error line and every schema issue line get the theme color `mark_color` and a `!` in a gutter; hover it for the message. A `DataEdit` owns the line background colors of its text: the next check clears the marked lines, so do not use them for other marks.
- Nothing runs per frame: one internal `Timer` restarts when the text changes.

| Format | Highlighter | Parse |
|---|---|---|
| `DataTable.FORMAT_JSON` | strings, numbers | `JSON` |
| `DataTable.FORMAT_CSV` | one color per column, quoted cells over lines | `CSV` |
| `DataTable.FORMAT_INI` | sections, strings, comments | `INI` |
| `DataTable.FORMAT_XML` | tags, attributes, comments, CDATA | `XML` |
| `DataTable.FORMAT_YAML` | keys, strings, comments | `YAML` (module) |
| `DataTable.FORMAT_TOML` | tables, keys, strings, comments | `TOML` (module) |

## Check a text

**GDScript**
```gdscript
var edit := DataEdit.new()
add_child(edit)
edit.format = DataTable.FORMAT_JSON
edit.text = '{ "name": "Castle", "units": [1, 2, }'
edit.check()
print("State: ", edit.get_check_state(), " line ", edit.get_error_line(), ": ", edit.get_error_message())
```
<sub>[`minimal-test-projects/data-edit/scripts/gd/Example.gd`, lines 8-13](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/data-edit/scripts/gd/Example.gd#L8-L13)</sub>

**C#**
```csharp
var edit = new DataEditControl();
AddChild(edit);
edit.Format = DataTable.Format.Json;
edit.Text = "{ \"name\": \"Castle\", \"units\": [1, 2, }";
edit.Check();
GD.Print("State: ", edit.GetCheckState(), " line ", edit.GetErrorLine(), ": ", edit.GetErrorMessage());
```
<sub>[`minimal-test-projects/data-edit/scripts/cs/Example.cs`, lines 12-17](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/data-edit/scripts/cs/Example.cs#L12-L17)</sub>

**C++ (GDExtension)**
```cpp
DataEdit *edit = memnew(DataEdit);
add_child(edit);
edit->set_format(DataTable::FORMAT_JSON);
edit->set_text("{ \"name\": \"Castle\", \"units\": [1, 2, }");
edit->check();
print_line(itos(edit->get_check_state()) + " line " + itos(edit->get_error_line()) + ": " + edit->get_error_message());
```

Lines and columns are 1-based. `check()` is synchronous; without it, the check runs after the pause.

## React to the result

**GDScript**
```gdscript
edit.checked.connect(func(state: DataEdit.CheckState) -> void: print("Checked: ", state))
```
<sub>[`minimal-test-projects/data-edit/scripts/gd/Example.gd`, lines 16-16](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/data-edit/scripts/gd/Example.gd#L16-L16)</sub>

**C#**
```csharp
edit.Checked += state => GD.Print("Checked: ", state);
```
<sub>[`minimal-test-projects/data-edit/scripts/cs/Example.cs`, lines 20-20](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/data-edit/scripts/cs/Example.cs#L20-L20)</sub>

**C++ (GDExtension)**
```cpp
edit->connect("checked", callable_mp(this, &MyPanel::_on_checked));
```

## Parse into a resource

A `target` (`JSON`, `CSV`, `INI`, `XML`, `YAML` or `TOML`) receives the parsed text with the kept text, so the target always holds the data of the editor. The format follows the target. Without a target, a temporary instance is used for one check and thrown away, so the parsed data of a large text is not kept. Setting a target resets the state of the last check. A target that already holds the text is not parsed again.

**GDScript**
```gdscript
var mod := YAML.new()
var yaml_edit := DataEdit.new()
add_child(yaml_edit)
yaml_edit.target = mod
yaml_edit.text = "name: Castle # a comment\nunits:\n  - id: knight\n"
yaml_edit.check()
print("Format: ", yaml_edit.format, " name: ", mod.data["name"])
```
<sub>[`minimal-test-projects/data-edit/scripts/gd/Example.gd`, lines 21-27](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/data-edit/scripts/gd/Example.gd#L21-L27)</sub>

**C#**
```csharp
var mod = new Yaml();
var yamlEdit = new DataEditControl();
AddChild(yamlEdit);
yamlEdit.Target = mod;
yamlEdit.Text = "name: Castle # a comment\nunits:\n  - id: knight\n";
yamlEdit.Check();
GD.Print("Format: ", yamlEdit.Format, " name: ", mod.Data.AsGodotDictionary()["name"]);
```
<sub>[`minimal-test-projects/data-edit/scripts/cs/Example.cs`, lines 25-31](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/data-edit/scripts/cs/Example.cs#L25-L31)</sub>

**C++ (GDExtension)**
```cpp
Ref<YAML> mod;
mod.instantiate();
DataEdit *edit = memnew(DataEdit);
edit->set_target(mod);
edit->set_text("name: Castle # a comment\nunits:\n  - id: knight\n");
edit->check();
```

## Check against a schema

With a `schema` (a `DataTableSchema`), the parsed data is validated and the line of every issue is marked (at most 200 issues per check). `get_validation()` returns the full result.

**GDScript**
```gdscript
var hp := DataTableColumn.new()
hp.name = &"hp"
hp.type = TYPE_INT
var schema := DataTableSchema.new()
schema.add_column(hp)
var csv_edit := DataEdit.new()
add_child(csv_edit)
csv_edit.format = DataTable.FORMAT_CSV
csv_edit.schema = schema
csv_edit.text = "hp\n5\nlots\n"
csv_edit.check()
print("Issue lines: ", csv_edit.get_issue_lines())
```
<sub>[`minimal-test-projects/data-edit/scripts/gd/Example.gd`, lines 30-41](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/data-edit/scripts/gd/Example.gd#L30-L41)</sub>

**C#**
```csharp
var hp = new DataTableColumn();
hp.Name = "hp";
hp.Type = Variant.Type.Int;
var schema = new DataTableSchema();
schema.AddColumn(hp);
var csvEdit = new DataEditControl();
AddChild(csvEdit);
csvEdit.Format = DataTable.Format.Csv;
csvEdit.Schema = schema;
csvEdit.Text = "hp\n5\nlots\n";
csvEdit.Check();
GD.Print("Issue lines: ", string.Join(", ", csvEdit.GetIssueLines()));
```
<sub>[`minimal-test-projects/data-edit/scripts/cs/Example.cs`, lines 34-45](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/data-edit/scripts/cs/Example.cs#L34-L45)</sub>

**C++ (GDExtension)**
```cpp
edit->set_format(DataTable::FORMAT_CSV);
edit->set_schema(ResourceLoader::load("res://mods/mod_schema.tres"));
edit->set_text("hp\n5\nlots\n");
edit->check();
```

## Patch the text

`splice(from, to, text)` replaces a range (character offsets, a line break counts as one) as one edit. The caret, scroll position and folded regions stay; the undo history is cleared afterwards, so whoever patches owns the undo of the patch.

**GDScript**
```gdscript
edit.splice(0, 1, "{\n")
```
<sub>[`minimal-test-projects/data-edit/scripts/gd/Example.gd`, lines 44-44](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/data-edit/scripts/gd/Example.gd#L44-L44)</sub>

**C#**
```csharp
edit.Splice(0, 1, "{\n");
```
<sub>[`minimal-test-projects/data-edit/scripts/cs/Example.cs`, lines 48-48](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/data-edit/scripts/cs/Example.cs#L48-L48)</sub>

**C++ (GDExtension)**
```cpp
edit->splice(0, 1, "{\n");
```

## Large texts

- The check after a pause runs up to 256 KiB. Above that the state is `SKIPPED` until you call `check()`.
- `check()` runs up to `max_check_size` bytes; `-1` uses the project setting `filesystem/data_tables/document_limit_mb` (4 MiB).
- The script editor sets it from its own setting `text_editor/data_files/live_parse_max_size_mb`.

A parse error marks its line with the mark color and a `!` in the gutter; fixing the text removes the mark.

![A missing comma in a JSON file: line 5 is marked and the Data Tables dock shows no rows](images/Data-Edit/json_error_mark.png)

![The comma is back: the mark is gone and the Data Tables dock shows the rows again](images/Data-Edit/json_fixed.png)

## Colors

![A YAML file with colored keys, numbers and a comment](images/Data-Edit/yaml_colors.png)

The colors are theme items of `DataEdit` (`mark_color`, `mark_gutter_color`, `symbol_color`, `number_color`, `string_color`, `comment_color`, `keyword_color`, `function_color`, `member_variable_color`, `base_type_color`); the text color is `font_color`. The script editor shows its own highlighter colors from the editor settings.

## Further

### Reference

- [`Class-DataEdit`](Class-DataEdit)
- [`Class-TextDataFile`](Class-TextDataFile), [`Text-Files`](Text-Files), [`Class-JSON`](Class-JSON)

### Platforms

All platforms, in the editor and in exported games. On the Web the check parses on the main thread, bounded by the delay and the size limits. YAML and TOML need their modules; without them the text stays plain and one warning is printed.

## Limitations

- Only the six text formats; `FORMAT_BINARY` and `FORMAT_SQLITE` print an error.
- `DataEdit` writes text only. It has no `set_data()`; read the data from `target.data`.
- The check parses the whole text; there is no incremental parse.
- A highlighter you set yourself replaces the built-in one for good.

## Measurements

Windows 11, 24 threads, editor build with tests (`target=editor`, mono), unit test `measure: one JSON check by text size`, `Expected | Measured`.

| Case | Expected | Measured |
|---|---|---|
| JSON, 64 KiB | under 100 ms | 3.8 ms |
| JSON, 256 KiB | under 100 ms | 16.3 ms |
| JSON, 1 MiB (only `check()`, the pause skips it above 256 KiB) | under 500 ms | 82.7 ms |
| Other formats | not measured: the highlighters are line based and the check is the parser of the format | - |
