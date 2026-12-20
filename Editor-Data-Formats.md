# Editor Data Formats

> [!IMPORTANT]
> **VERSION:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810) [!882](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/882)

`EditorDataFormat` is what a data file module registers in the editor; `EditorDataFormats` is the list. Docks and menus (Serialize As, Deserialize From, the data docks) use only these classes and never name a concrete format. Editor only. Related: [[Data-Mapper]], [[Data-Layout]], [[Class-EditorDataFormat]], [[Class-EditorDataFormats]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [GDScript](#gdscript)<br>
&emsp;3.2\. [C#](#c)<br>
&emsp;3.3\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Further](#further)<br>
5\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it
- Serialize As and Deserialize From menus and the file dialogs (`get_file_filters()`).

## Data model and files
- A format has a name (unique), file endings, `nests()` (nested values or flat tables), and an optional options `Resource`.
- Virtuals: `_get_format_name`, `_get_file_endings`, `_nests`, `_create_options`, `_get_layout_class`, `_write_file`, `_read_file`, `_list_tables`, `_get_tree`, `_set_value`.
- Calls return a `DataResult`; `write_file` returns `ERR_UNAVAILABLE` if the format does not write.

## Use it
### GDScript
```gdscript
# Shape from the class reference; no test project example yet.
var format := MyFormat.new()  # extends EditorDataFormat, in an EditorPlugin
EditorDataFormats.register_format(format)
var json := EditorDataFormats.get_format("JSON")
var result := json.read_file("res://items.json")
```
### C#
- Missing: no example in the test project yet.
### C++ (GDExtension)
- Missing: no example in the test project yet.

## Further
- `register_format` returns `ERR_INVALID_PARAMETER` without name or ending, `ERR_ALREADY_EXISTS` for a taken name.
- Lookup: `get_format`, `get_format_for_file`, `get_format_names`, `has_format`, `unregister_format`.
- Platforms: editor only, not in exported games.
- Issue: #830

## Measurements
- Not measured for this feature.
