# TextInsertionValues

> [!IMPORTANT]
> **CREATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#342](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/342)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A set of named values for the placeholders of [TextInsertionServer](Class-TextInsertionServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [priority](#priority)<br>
&emsp;4.2\. [values](#values)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_value](#get_value)<br>
&emsp;5.2\. [has_value](#has_value)<br>
&emsp;5.3\. [remove_value](#remove_value)<br>
&emsp;5.4\. [set_from_data_table](#set_from_data_table)<br>
&emsp;5.5\. [set_value](#set_value)<br>
&emsp;5.6\. [to_data_table](#to_data_table)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`TextInsertionValues` holds values for placeholders such as `{game_name}` or `{max_level}`. Edit `values` in the inspector as a table of names and values, save the resource as `.tres` or `.res` and add it with `TextInsertionServer.add_values()`, or list it in `ProjectSettings.internationalization/text_insertion/default_values` to add it at startup.

Several resources can be added at once, for example one for the base game and one per DLC or mod. The resource with the higher `priority` wins when several have the same name.

**GDScript**
```gdscript
var values = TextInsertionValues.new()
values.set_value(&"game_name", "Star Harbor")
TextInsertionServer.add_values(values)

# Values from a JSON file.
values.values = JSON.parse_string(FileAccess.get_file_as_string("res://data/names.json"))
```

**C#**
```csharp
var values = new TextInsertionValues();
values.SetValue("game_name", "Star Harbor");
TextInsertionServer.AddValues(values);

// Values from a JSON file.
var data = Json.ParseString(FileAccess.GetFileAsString("res://data/names.json")).AsGodotDictionary();
foreach (var entry in data)
{
    values.SetValue(entry.Key.AsStringName(), entry.Value);
}
```

**C++ (GDExtension)**
```cpp
Ref<TextInsertionValues> values;
values.instantiate();
values->set_value("game_name", "Star Harbor");
TextInsertionServer::get_singleton()->add_values(values);
```

**Note:** Resources hold values only, no code. Change them on the main thread.


## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.2.0 | `int` | [priority](#priority) | `0` |
| 0.2.0 | `Dictionary[StringName, Variant]` | [values](#values) | `{}` |


## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.0 | `Variant` | [get_value](#get_value)(name: `StringName`, default: `Variant` = null) const |
| 0.2.0 | `bool` | [has_value](#has_value)(name: `StringName`) const |
| 0.2.0 | `void` | [remove_value](#remove_value)(name: `StringName`) |
| 0.3.0 | `Error` | [set_from_data_table](#set_from_data_table)(table: `DataTable`) |
| 0.2.0 | `void` | [set_value](#set_value)(name: `StringName`, value: `Variant`) |
| 0.3.0 | `DataTable` | [to_data_table](#to_data_table)() const |


## Property Descriptions

### priority
`int` **priority** = `0`
- `void set_priority(value: int)`
- `int get_priority()`

The order among the resources added to [TextInsertionServer](Class-TextInsertionServer): a higher priority is asked first. With equal priority, the resource added later wins.

### values
`Dictionary[StringName, Variant]` **values** = `{}`
- `void set_values(value: Dictionary[StringName, Variant])`
- `Dictionary[StringName, Variant] get_values()`

The values by name. `String` keys are converted to `StringName`.

**Note:** The returned dictionary is a copy. Use `set_value()` or assign a whole dictionary to change the values.


## Method Descriptions

### get_value
`Variant` **get_value**(name: `StringName`, default: `Variant` = null) const

Returns the value for `name`, or `default` if there is none.

### has_value
`bool` **has_value**(name: `StringName`) const

Returns `true` if a value for `name` exists.

### remove_value
`void` **remove_value**(name: `StringName`)

Removes the value for `name` and emits `Resource.changed`.

### set_from_data_table
`Error` **set_from_data_table**(table: `DataTable`)

Replaces the values with the rows of `table`. The table needs the columns `insertion` and `text`. A `text` that reads as an integer or a float becomes a number, any other text stays a `String`. This is the inverse of `to_data_table()` for `String`, `int` and `float` values only: a `String` such as `"42"` comes back as a number, and other types such as `bool`, `Vector2` or `Color` come back as the `String` that `to_data_table()` wrote. A row without an `insertion` is skipped. Emits `Resource.changed`. Returns `ERR_INVALID_PARAMETER` if `table` is `null` and `ERR_INVALID_DATA` if a column is missing or an `insertion` is twice in the table. In both cases the values are not changed.

### set_value
`void` **set_value**(name: `StringName`, value: `Variant`)

Sets the value for `name` and emits `Resource.changed`.

### to_data_table
`DataTable` **to_data_table**() const

Returns a new `DataTable` with one row per value and two `String` columns: `insertion` (the name) and `text` (the value as text: strings, numbers and other types as `str()` writes them). The table is a copy: changing it does not change the values until `set_from_data_table()` is called.

**GDScript**
```gdscript
var table = values.to_data_table()
table.set_cell(0, table.find_column("text"), "12")
values.set_from_data_table(table)
```

**C#**
```csharp
DataTable table = values.ToDataTable();
table.SetCell(0, table.FindColumn("text"), "12");
values.SetFromDataTable(table);
```


## Guides

- [Guide: Text Insertion](Text-Insertion)
- [Localization](Localization)

