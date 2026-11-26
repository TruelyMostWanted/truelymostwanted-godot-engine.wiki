# JSON

**Inherits:** `Resource`

Godot's `JSON` class, extended in this engine with [serialize](#serialize) and [deserialize](#deserialize) for resources. This page describes the additions only; everything else is in the [Godot class reference](https://docs.godotengine.org/en/latest/classes/class_json.html).

> This page lists only what this engine adds to `JSON`. Everything else is described in the official [JSON](https://docs.godotengine.org/en/stable/classes/class_json.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [deserialize](#deserialize)<br>
&emsp;4.2\. [serialize](#serialize)
<!-- /toc -->

## Description

`JSON.stringify()` writes plain data and keeps an `Object` as it is; `JSON.parse_string()` returns plain data. To write a `Resource` with its stored properties, sub-resources and type marker, use [serialize](#serialize); [deserialize](#deserialize) creates the resource again. Both are shortcuts for `ResourceTextSerializer` with `FORMAT_JSON` and return exactly the text `ResourceSaver` writes into a `.json` file. The other format classes [XML](Class-XML), [INI](Class-INI), [CSV](Class-CSV) and [TOML](Class-TOML) have the same two methods.

In C# the class is called `Json`.

**GDScript**
```gdscript
var text := JSON.serialize(settings)
var copy := JSON.deserialize(text) as AudioSettings
```

**C#**
```csharp
string text = Json.Serialize(settings);
var copy = (AudioSettings)Json.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
String text = JSON::serialize(settings);
Ref<AudioSettings> copy = JSON::deserialize(text);
```

## Tutorials

- [Guide: Text serialization](Text-Serialization)

## Methods

| Return | Signature |
|---|---|
| `Resource` | [deserialize](#deserialize)(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) static |
| `String` | [serialize](#serialize)(resource: `Resource`, options: `SerializerOptions` = `null`) static |

## Method Descriptions

### deserialize

`Resource` **deserialize**(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) static

Creates a `Resource` from JSON `text` written by [serialize](#serialize). The class comes from the key `"$type"` of the root object, or from `type_hint`. Returns `null` and prints an error if the text can't be read. The same as `ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_JSON, type_hint, options)`.

**Note:** Use `parse()` or `parse_string()` for plain data; [deserialize](#deserialize) is for resources only.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.include_type_marker = false
var text := JSON.serialize(settings, options)
var copy := JSON.deserialize(text, &"AudioSettings") as AudioSettings # Without the marker, the hint is needed.
```

**C#**
```csharp
string text = Json.Serialize(settings, new SerializerOptions { IncludeTypeMarker = false });
var copy = (AudioSettings)Json.Deserialize(text, "AudioSettings");
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_include_type_marker(false);
String text = JSON::serialize(settings, options);
Ref<AudioSettings> copy = JSON::deserialize(text, "AudioSettings");
```

### serialize

`String` **serialize**(resource: `Resource`, options: `SerializerOptions` = `null`) static

Returns `resource` as JSON text, with its stored properties, sub-resources and the type marker `"$type"`. `options` controls indentation, key order and more (see [SerializerOptions](Class-SerializerOptions)); `null` uses the project settings `filesystem/resources/text_formats/*`. Returns an empty `String` and prints an error if the resource can't be written. The same as `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_JSON, options)`.

**Note:** `stringify()` writes plain data and keeps an `Object` as it is; use [serialize](#serialize) for resources.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.indent = ""
options.sort_keys = true
var line := JSON.serialize(settings, options) # One line, keys sorted.
```

**C#**
```csharp
string line = Json.Serialize(settings, new SerializerOptions { Indent = "", SortKeys = true });
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_indent("");
options->set_sort_keys(true);
String line = JSON::serialize(settings, options);
```
