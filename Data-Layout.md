# Data Layout

> [!IMPORTANT]
> **VERSION:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810) [!882](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/882) [!891](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/891)

A `DataLayout` holds the names and types of one record: no defaults, no rules. Formats without types (CSV, INI, XML) and the data docks use it. Replaces `DataTableSchema`. Related: [[Data-Mapper]], [[Class-DataLayout]], [[Class-DataLayoutColumn]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [GDScript](#gdscript)<br>
&emsp;3.2\. [C#](#c)<br>
&emsp;3.3\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Create a layout](#create-a-layout)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it
- Data docks and the table editor use it for column types.
- A file `name_data_layout.ext` next to the data file holds the columns as a record set.

## Data model and files
- `DataLayout.columns`: ordered `DataLayoutColumn`.
- Column: `name` (snake_case, matched in any of the four cases), `value_type` (`Variant.Type`; `TYPE_NIL` = stays as read), `kind`, `enum_names`, `object_class`.
- `ColumnKind`: `KIND_NONE`, `KIND_ENUM`, `KIND_FLAGS`, `KIND_RESOURCE_PATH`, `KIND_NODE_PATH`.
- An invalid type and kind pair acts as `KIND_NONE` with a warning.

## Use it
### GDScript
<!-- embed: minimal-test-projects/data-layout/scripts/gd/Example.gd#L8-L12 -->
### C#
<!-- embed: minimal-test-projects/data-layout/scripts/cs/Example.cs#L11-L15 -->
### C++ (GDExtension)
- Missing: no C++ example in the test project yet.

## Create a layout
- `create_from_class(type, options)`: one column per stored variable; `selection` picks the columns.
- `create_from_array(array, options)`: typed array element type, or first element.
- `create_from_record(record)`: guessed from values; text with a leading zero stays a `String`.
- `convert_values(values)`: types text values read from CSV, INI or XML; a cell that does not convert keeps its text and adds a warning.
- `find_column(name)` / `get_column(name)`; `DataLayoutColumn.get_property_info()` feeds the stock editors.

## Further
- Platforms: all, including the web; no files, no threads.
- Issue: #833

## Measurements
- Not measured for this feature.
