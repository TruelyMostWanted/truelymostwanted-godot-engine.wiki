# TextDataFile

**Inherits:** [TextFile](Class-TextFile)

**Inherited By:** [JSON](Class-JSON), [CFG](Class-CFG), [CSV](Class-CSV), [INI](Class-INI), [XML](Class-XML), YAML, TOML

A text file that is parsed into `data`. It replaces the former `TextDataFile`. It keeps the text, so that `get_text()` returns the original text while `data` is unchanged.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [data](#data)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [clear](#clear)<br>
&emsp;6.2\. [encode_to_text](#encode_to_text)<br>
&emsp;6.3\. [get_parsed_text](#get_parsed_text)<br>
&emsp;6.4\. [get_recognized_extensions](#get_recognized_extensions)<br>
&emsp;6.5\. [get_save_text](#get_save_text)<br>
&emsp;6.6\. [is_recognized_path](#is_recognized_path)<br>
&emsp;6.7\. [load](#load)<br>
&emsp;6.8\. [parse](#parse)<br>
&emsp;6.9\. [save](#save)<br>
&emsp;6.10\. [set_text](#set_text)<br>
&emsp;6.11\. [validate](#validate)
<!-- /toc -->

## Description

`TextDataFile` is the base of the data formats. Its `data` is a `Variant` (`Dictionary`, `Array` or a value, depending on the class). [parse](#parse) reads a text into `data`, [encode_to_text](#encode_to_text) writes `data` as text. [set_text](#set_text) parses the text and keeps it. [validate](#validate) checks `data` against a [DataTableSchema](Class-DataTable).

Each class has its own extensions, see [get_recognized_extensions](#get_recognized_extensions). See [Guide: Text Files](Text-Files).

**GDScript**
```gdscript
var json := JSON.new()
json.parse('{"hp": 10}')
json.data["hp"] = 12
var text := json.encode_to_text()
```

**C#**
```csharp
var json = new Json();
json.Parse("{\"hp\": 10}");
json.Data.AsGodotDictionary()["hp"] = 12;
string text = json.EncodeToText();
```

**C++ (GDExtension)**
```cpp
Ref<JSON> json;
json.instantiate();
json->parse("{\"hp\": 10}");
json->get_data().operator Dictionary()["hp"] = 12;
String text = json->encode_to_text();
```

## Tutorials

- [Guide: Text Files](Text-Files)

## Properties

| Type | Name | Default |
|---|---|---|
| `Variant` | [data](#data) | `null` |

## Methods

| Return | Signature |
|---|---|
| `Error` | [parse](#parse)(text: `String`, keep_text: `bool` = `false`) |
| `String` | [encode_to_text](#encode_to_text)() const |
| `Error` | [get_save_text](#get_save_text)(text: `String`, error: `String`) const |
| `String` | [get_parsed_text](#get_parsed_text)() const |
| `void` | [set_text](#set_text)(text: `String`) |
| `void` | [clear](#clear)() |
| `DataTableValidation` | [validate](#validate)(schema: `DataTableSchema`, options: `DataTableValidationOptions` = `null`) const |
| `PackedStringArray` | [get_recognized_extensions](#get_recognized_extensions)() const |
| `bool` | [is_recognized_path](#is_recognized_path)(path: `String`) const |
| `Error` | [load](#load)(path: `String`) |
| `Error` | [save](#save)(path: `String`) |

## Property Descriptions

### data
`Variant` **data** = `null`
- `void set_data(value: Variant)`
- `Variant get_data()`

The parsed data. Setting it marks the kept text as outdated: `get_text()` then returns the encoded data.

## Method Descriptions

### clear
`void` **clear**()

Clears `data`, the kept text and the error.

### encode_to_text
`String` **encode_to_text**() const

Writes `data` as text in the format of the class.

### get_parsed_text
`String` **get_parsed_text**() const

Returns the text that was last parsed or set. Use it to see the text the user wrote, with comments.

### get_recognized_extensions
`PackedStringArray` **get_recognized_extensions**() const

Returns the extensions this class reads and writes, for example `[".cfg"]` for [CFG](Class-CFG).

### get_save_text
`Error` **get_save_text**(text: `String`, error: `String`) const

Returns the text that [save](#save) writes. The kept text is used when `data` is unchanged.

### is_recognized_path
`bool` **is_recognized_path**(path: `String`) const

Returns `true` if the extension of `path` is one of [get_recognized_extensions](#get_recognized_extensions).

### load
`Error` **load**(path: `String`)

Reads the file at `path` and parses it into `data`. Returns `OK` on success.

### parse
`Error` **parse**(text: `String`, keep_text: `bool` = `false`)

Parses `text` into `data`. With `keep_text` set to `true`, the text is kept. On an error, read `get_error_message()`, `get_error_line()` and `get_error_column()` of [TextFile](Class-TextFile).

### save
`Error` **save**(path: `String`)

Writes `data` to `path`. The extension must be one of [get_recognized_extensions](#get_recognized_extensions), otherwise the result is `ERR_FILE_UNRECOGNIZED`.

### set_text
`void` **set_text**(text: `String`)

Parses `text` and keeps it. Same as [parse](#parse) with `keep_text` set to `true`.

### validate
`DataTableValidation` **validate**(schema: `DataTableSchema`, options: `DataTableValidationOptions` = `null`) const

Checks `data` against `schema` and returns the issues, with line numbers where the text is known. `options` `null` uses the default options.

**GDScript**
```gdscript
var json := JSON.new()
var result := json.validate(schema)
```

**C#**
```csharp
var json = new Json();
var result = json.Validate(schema);
```

**C++ (GDExtension)**
```cpp
Ref<JSON> json;
json.instantiate();
Ref<DataTableValidation> result = json->validate(schema);
```
