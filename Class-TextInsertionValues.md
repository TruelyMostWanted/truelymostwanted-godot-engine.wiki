# TextInsertionValues

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A set of named values for the placeholders of [TextInsertionServer](Class-TextInsertionServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [priority](#priority)<br>
&emsp;5.2\. [values](#values)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_value](#get_value)<br>
&emsp;6.2\. [has_value](#has_value)<br>
&emsp;6.3\. [remove_value](#remove_value)<br>
&emsp;6.4\. [set_value](#set_value)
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

## Tutorials

- [Guide: Text Insertion](342-feature-text-insertion-server)

## Properties

| Type | Name | Default |
|---|---|---|
| `int` | [priority](#priority) | `0` |
| `Dictionary[StringName, Variant]` | [values](#values) | `{}` |

## Methods

| Return | Signature |
|---|---|
| `Variant` | [get_value](#get_value)(name: `StringName`, default: `Variant` = null) const |
| `bool` | [has_value](#has_value)(name: `StringName`) const |
| `void` | [remove_value](#remove_value)(name: `StringName`) |
| `void` | [set_value](#set_value)(name: `StringName`, value: `Variant`) |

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

### set_value
`void` **set_value**(name: `StringName`, value: `Variant`)

Sets the value for `name` and emits `Resource.changed`.
