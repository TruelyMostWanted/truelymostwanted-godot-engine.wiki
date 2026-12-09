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
&emsp;6.5\. [load](#load)<br>
&emsp;6.6\. [parse](#parse)<br>
&emsp;6.7\. [save](#save)<br>
&emsp;6.8\. [set_text](#set_text)<br>
&emsp;6.9\. [validate](#validate)
<!-- /toc -->

## Description

[TextDataFile](Class-TextDataFile) holds the parsed `data` of one text file. It is the abstract base of [INI](Class-INI), [CSV](Class-CSV), [XML](Class-XML), [TOML](Class-TOML) and [YAML](Class-YAML) and of formats added by modules or extensions; use one of those classes. Like [JSON](Class-JSON), these classes are [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)s: `load("res://x.ini")` of a plain file returns the format resource, while files with a `$type` marker load as the serialized resource. Plain files load with the project default options.

[TextDataFile](Class-TextDataFile) is the text document of a data file, nothing else: `parse()` with the kept text, the error with line and column, [`TextFile.load()`](Class-TextFile#load) and [`TextFile.save()`](Class-TextFile#save), `validate()` and the file extensions. It holds no data model shared by the formats. Each format class gives `data` its own type ([CSV](Class-CSV): [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of rows, [INI](Class-INI), [XML](Class-XML) and [TOML](Class-TOML): [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), [YAML](Class-YAML): any value) and has its own API to read and edit it, such as [`CSV.get_cell()`](Class-CSV#get_cell), [`INI.set_value()`](Class-INI#set_value), [`XML.get_root()`](Class-XML#get_root), [`TOML.get_value()`](Class-TOML#get_value) or [`YAML.get_value()`](Class-YAML#get_value). The loaders, the text editor and the serializer treat all formats alike through this class; the editor has an inspector per format, and docks by use: the Data Tree dock for the structure of every format and the Data Tables dock shared by every format with a table (translation CSVs included). [JSON](Class-JSON) is not a [TextDataFile](Class-TextDataFile), but works the same way.

`parse()` reads text into `data`. With `keep_text`, the text is kept (also if it has errors, like `data` after `parse()`) and written back as it is on save while `data` is unchanged, so comments and formatting survive. The editor keeps the text of files it opens; exported games do not, to save memory.

The instance methods [`TextFile.load()`](Class-TextFile#load) and [`TextFile.save()`](Class-TextFile#save) work like `ConfigFile.load()` and `ConfigFile.save()`: they do not use the resource cache and do not set `Resource.resource_path`. In exported games `res://` is read-only, so save to `user://`.

Changing the data (in the inspector, by setting `data`, or with the editing methods of the subclasses such as [`INI.set_value()`](Class-INI#set_value), [`CSV.set_cell()`](Class-CSV#set_cell) or the writes of [XMLElement](Class-XMLElement)) drops the kept text, so comments and formatting are lost on the next save.

The text options (indentation, delimiter, ...) are properties of the format classes themselves, for example [`CSV.delimiter`](Class-CSV#delimiter) or [`JSON.indent`](Class-JSON#indent), not of this class.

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
| `String` | [get_parsed_text](#get_parsed_text)() const |
| `void` | [set_text](#set_text)(text: `String`) |
| `void` | [clear](#clear)() |
| `DataTableValidation` | [validate](#validate)(schema: `DataTableSchema`, options: `DataTableValidationOptions` = `null`) const |
| `PackedStringArray` | [get_recognized_extensions](#get_recognized_extensions)() const |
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
