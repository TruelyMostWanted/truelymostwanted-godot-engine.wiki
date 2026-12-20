# YAMLOptions

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

How a YAML file is written and read: indent width, quotes, entry name, layout, mapping.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [build_on_worker](#build_on_worker)<br>
&emsp;4.2\. [indent_width](#indent_width)<br>
&emsp;4.3\. [layout](#layout)<br>
&emsp;4.4\. [mapping](#mapping)<br>
&emsp;4.5\. [name](#name)<br>
&emsp;4.6\. [quotes](#quotes)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [create_from_project_settings](#create_from_project_settings)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

[YAMLOptions](Class-YAMLOptions) holds what the YAML calls need beyond the value: the [indent_width](#indent_width), the [quotes](#quotes) style, the entry [name](#name), a [layout](#layout) that types plain values, and the [mapping](#mapping) of objects to values. `YAMLOptions.new()` has the engine defaults. A call without options uses the Project Settings `data_files/yaml/*` and `data_files/mapping/*`; [create_from_project_settings](#create_from_project_settings) fills a new object with them.

See [YAML](YAML).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.3 | `bool` | [build_on_worker](#build_on_worker) | `false` |
| 0.3.3 | `int` | [indent_width](#indent_width) | `2` |
| 0.3.3 | `DataLayout` | [layout](#layout) |  |
| 0.3.3 | `DataMapperOptions` | [mapping](#mapping) | `null` |
| 0.3.3 | `String` | [name](#name) | `""` |
| 0.3.3 | `int` | [quotes](#quotes) | `0` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `YAMLOptions` | [create_from_project_settings](#create_from_project_settings)() static |

## Property Descriptions

### build_on_worker
Reserved for `request_` calls that build resources of classes without a converter on a worker thread. Ignored without threads (Web).

### indent_width
The spaces of one level, `2` to `8`. YAML allows no tabs; other values are refused with an error. YAML is always written in block style, there is no "one line" value.

### layout
Types plain values when a call names no type (enum names, colors, `vector2i`). A layout file next to the data wins over it.

### mapping
How objects become plain values: enum form, color form, name case, selection. Setting `null` gives a fresh default.

### name
The entry of the top mapping that holds the sequence. Empty: the top of the file is the sequence (`- id: kills`). With `items`: `items:` with the sequence under it. The reader takes exactly that entry or fails with `ERR_DOES_NOT_EXIST`; the writer replaces it and copies the other entries.

### quotes
The quote character for texts that must be quoted (a text that would read back as a number, `true`, `null` or `yes`, or that starts with an indicator). A text with a line break or a control character is always double-quoted. Values of the enum `QuoteStyle`: `QUOTE_STYLE_DOUBLE` and `QUOTE_STYLE_SINGLE`; the default comes from the Project Setting `data_files/yaml/quotes`.

## Method Descriptions

### create_from_project_settings
Returns new options filled from the Project Settings `data_files/yaml/indent_width`, `data_files/yaml/quotes` and `data_files/mapping/*`.

## Example

**GDScript**
```gdscript
var options := YAMLOptions.new()
options.name = "items"
YAMLSerializer.serialize_to_file("user://items.yaml", items, options)
```

**C#**
```csharp
var options = new YamlOptions { Name = "items" };
YamlSerializer.SerializeToFile("user://items.yaml", items, options);
```

## Guides

- No guide yet.
