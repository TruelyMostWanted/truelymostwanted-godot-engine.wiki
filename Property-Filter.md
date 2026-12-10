# Property Filter

Choose which properties of a class become columns of a table or keys of a file, and how nested resources are written. Works with `DataTable.create_from_array()`, `DataTable.save_array()` and `DataTable.load_array()`.

<!-- toc -->
**Contents**

1\. [The problem](#the-problem)<br>
2\. [Options](#options)<br>
3\. [Nested resources](#nested-resources)<br>
4\. [Text options](#text-options)<br>
5\. [Example](#example)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## The problem

- `DataTable.create_from_array()` took every stored property of the whole class chain.
- A nested resource (`data: ItemData`) was one cell, or in CSV one cell of Godot text.

## Options

`SerializerOptions` has three properties for this:

| Property | Meaning |
|---|---|
| `property_filter` | `PackedStringArray` of entries, empty = all properties |
| `filter_mode` | `FILTER_INCLUDE_ONLY` (default) or `FILTER_EXCLUDE` |
| `nested_mode` | `NESTED_DEFAULT`, `NESTED_OBJECT`, `NESTED_FLATTEN`, `NESTED_PATH` |

Entries are `prefix:value`. No prefix means `p:`.

- `p:visible`: one property. `p:data.price`: a field of a nested resource.
- `c:Control`: every property the class itself declares, without inherited ones. Script classes work (`c:Player`, GDScript `class_name` or a C# class).
- `t:Color`: every property of that Variant type (`t:int`, `t:Vector2`).
- The prefixes mix: `["p:visible", "c:Control", "t:Color"]`.

Columns follow the filter order, a property appears once. With `FILTER_EXCLUDE` the table has all stored properties except the matches. An unknown entry gives one warning.

## Nested resources

- `NESTED_FLATTEN`: one column per field, `data.name`, `data.price`. This is the default for CSV and INI files.
- `NESTED_OBJECT`: one Dictionary cell.
- `NESTED_PATH`: the path of the resource.

`DataTable.load_array()` reads dotted columns back into the nested resource and creates it from the class of the property.

## Text options

The text of a file (delimiter, indent, ...) is set on the format resources: `CSV.delimiter`, `CSV.headers`, `JSON.indent`, `INI.value_style`, `XML.declaration`, `YAML.indent`. Pass an instance as the last argument (`format`, in `DataTable` `text_format`) of `save_array()`, `load_array()` or `save()`. `SerializerOptions` has no format field.

## Example

GDScript:

```gdscript
var options := SerializerOptions.new()
options.property_filter = PackedStringArray(["instance_id", "npc_id", "position", "data.price"])
options.nested_mode = SerializerOptions.NESTED_FLATTEN
var csv := CSV.new()
csv.delimiter = ";"
DataTable.save_array(npcs, "user://npcs.csv", options, csv)  # instance_id;npc_id;position;data.price
DataTable.load_array("user://npcs.csv", npcs, options, null, csv)
```

C#:

```csharp
var options = new SerializerOptions
{
    PropertyFilter = new[] { "instance_id", "npc_id", "position", "data.price" },
    NestedMode = SerializerOptions.NestedLayout.Flatten,
};
var csv = new Csv { Delimiter = ";" };
var rows = (Godot.Collections.Array)npcs; // as in the test project: a typed array of resources is passed as Godot.Collections.Array
DataTable.SaveArray(rows, "user://npcs.csv", options, csv);
DataTable.LoadArray("user://npcs.csv", rows, options, null, csv);
```

C++ (GDExtension):

```cpp
Ref<SerializerOptions> options;
options.instantiate();
PackedStringArray filter;
filter.push_back("c:Player");
options->set_property_filter(filter);
options->set_nested_mode(SerializerOptions::NESTED_FLATTEN);
Ref<CSV> csv;
csv.instantiate();
csv->set_delimiter(";");
DataTable::save_array(npcs, "user://npcs.csv", options, csv);
```

![Editor Output panel with CSV text using semicolons (instance_id;npc_id;position;data.price) and three rows, then the rows loaded back](images/Property-Filter/output-csv.png)

## Measurements

Load of 100000 rows per format (`median_ms` of one benchmark process per run, median of 5 runs), base `truely-godot-engine` against this branch, both built with the same flags, runs alternated. Expected: within 3 %.
Machine and build type: Windows 11, Ryzen 9 9900X, 64 GB RAM, editor build with Mono (`target=editor`, same flags for base and branch), unit-test benchmark run from the engine repo root.

| Format | Expected | Base ms | Branch ms | Change |
|---|---|---|---|---|
| CSV | within 3 % | 73.5 | 72.6 | -1.2 % |
| JSON | within 3 % | 84.5 | 82.1 | -2.8 % |
| INI | within 3 % | 135.7 | 137.6 | +1.4 % |
| XML | within 3 % | 102.2 | 101.9 | -0.3 % |
| YAML | within 3 % | 111.4 | 113.1 | +1.5 % |
| TOML | within 3 % | 138.8 | 138.0 | -0.6 % |

The machine was loaded during the runs, so the absolute times are higher than in #597; base and branch ran alternately.
